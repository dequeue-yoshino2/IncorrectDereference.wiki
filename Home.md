# スタックトレースの解析

## objc2kotlin.7

[URL](https://github.com/JetBrains/kotlin/blob/v1.6.0/kotlin-native/backend.native/compiler/ir/backend.native/src/org/jetbrains/kotlin/backend/konan/llvm/objcexport/ObjCExportCodeGenerator.kt#L771)

KotlinからObjective-Cのコード生成の時に埋め込まれる。

## Kotlin_ObjCExport_refFromObjC

[URL](https://github.com/JetBrains/kotlin/blob/829d1d887636689955b56beebdbb8725e908ef0f/kotlin-native/runtime/src/main/cpp/ObjCExport.mm#L548)

```
extern "C" OBJ_GETTER(Kotlin_ObjCExport_refFromObjC, id obj) {
  kotlin::AssertThreadState(kotlin::ThreadState::kRunnable);

  if (obj == nullptr) RETURN_OBJ(nullptr);
  auto msgSend = reinterpret_cast<ObjHeader* (*)(id self, SEL cmd, ObjHeader** slot)>(&objc_msgSend);
  RETURN_RESULT_OF(msgSend, obj, Kotlin_ObjCExport_toKotlinSelector); // <- Call KotlinBase.toKotlin()
}
```

## -[KotlinBase toKotlin:]

**KotlinBase.toKotlin()**

[URL](https://github.com/JetBrains/kotlin/blob/829d1d887636689955b56beebdbb8725e908ef0f/kotlin-native/runtime/src/objc/cpp/ObjCExportClasses.mm#L47)

```
-(KRef)toKotlin:(KRef*)OBJ_RESULT {
  RETURN_OBJ(refHolder.ref<ErrorPolicy::kTerminate>()); <- Call BackRefFromAssociatedObject.ref()
}
```

## _ZNK27BackRefFromAssociatedObject3refIL11ErrorPolicy3EEEP9ObjHeaderv

**BackRefFromAssociatedObject.ref()**

[URL](https://github.com/JetBrains/kotlin/blob/829d1d887636689955b56beebdbb8725e908ef0f/kotlin-native/runtime/src/main/cpp/MemorySharedRefs.cpp#L210)

```
template <ErrorPolicy errorPolicy>
ObjHeader* BackRefFromAssociatedObject::ref() const {
  kotlin::AssertThreadState(kotlin::ThreadState::kRunnable);
  RuntimeAssert(obj_ != nullptr, "no valid Kotlin object found");

  if (!ensureRefAccessible<errorPolicy>(obj_, context_)) {　<- Call ensureRefAccessible()
    return nullptr;
  }

  AdoptReferenceFromSharedVariable(obj_);
  return obj_;
}
```

```
template <ErrorPolicy errorPolicy>
bool ensureRefAccessible(ObjHeader* object, ForeignRefContext context) {
  static_assert(errorPolicy != ErrorPolicy::kIgnore, "Must've been handled by specialization");

  if (isForeignRefAccessible(object, context)) { // ここで”外部からアクセスしていいか”を確認している
    return true;
  }

  switch (errorPolicy) {
    case ErrorPolicy::kDefaultValue:
      return false;
    case ErrorPolicy::kThrow:
      throwIllegalSharingException(object);
    case ErrorPolicy::kTerminate:
      terminateWithIllegalSharingException(object);
  }
}
```

## _ZN12_GLOBAL__N_136terminateWithIllegalSharingExceptionEP9ObjHeader

**terminateWithIllegalSharingException()**

[URL](https://github.com/JetBrains/kotlin/blob/829d1d887636689955b56beebdbb8725e908ef0f/kotlin-native/runtime/src/main/cpp/MemorySharedRefs.cpp#L34)

```
RUNTIME_NORETURN inline void terminateWithIllegalSharingException(ObjHeader* object) {
#if KONAN_NO_EXCEPTIONS
  // This will terminate.
  throwIllegalSharingException(object); // ここか
#else
  try {
    throwIllegalSharingException(object); // ここ
  } catch (...) {
    // A trick to terminate with unhandled exception. This will print a stack trace
    // and write to iOS crash log.
    std::terminate();
  }
#endif
}
```

## _ZN12_GLOBAL__N_128throwIllegalSharingExceptionEP9ObjHeader

**throwIllegalSharingException()**

[URL](https://github.com/JetBrains/kotlin/blob/829d1d887636689955b56beebdbb8725e908ef0f/kotlin-native/runtime/src/main/cpp/MemorySharedRefs.cpp#L28)

```
RUNTIME_NORETURN inline void throwIllegalSharingException(ObjHeader* object) {
  // TODO: add some info about the context.
  // Note: retrieving 'type_info()' is supposed to be correct even for unowned object.
  ThrowIllegalObjectSharingException(object->type_info(), object); // ここまで来る
}
```

## ThrowIllegalObjectSharingException

**ThrowIllegalObjectSharingException()**

[URL](https://github.com/JetBrains/kotlin/blob/829d1d887636689955b56beebdbb8725e908ef0f/kotlin-native/runtime/src/main/kotlin/kotlin/native/concurrent/Internal.kt#L113)

```
@ExportForCppRuntime
internal fun ThrowIllegalObjectSharingException(typeInfo: NativePtr, address: NativePtr) {
    val description = DescribeObjectForDebugging(typeInfo, address)
    throw IncorrectDereferenceException("illegal attempt to access non-shared $description from other thread")
}
```

# まとめ

- Kotlinで定義したクラスは暗黙的にKotlinBaseを継承している
- Kotlinで定義したクラスは生成元のスレッド情報を保持している
- getterにアクセスした時などに呼び出し元スレッドの確認が行われる
- 生成元スレッド以外から呼び出された時にIncorrectDereferenceExceptionをスローする

# 補足

[このあたり](https://github.com/JetBrains/kotlin/blob/v1.6.0/kotlin-native/runtime/src/legacymm/cpp/Memory.cpp)が呼び出し元チェック処理っぽい。

**runtime/src/legacymm/cpp/Memory.cpp** 

パスにLegacy Memory Modelと書いてあるあたり構造的に問題があることは自覚していて、[新メモリモデル](https://github.com/JetBrains/kotlin/blob/master/kotlin-native/NEW_MM.md)に移行したいと言う意思が見える。