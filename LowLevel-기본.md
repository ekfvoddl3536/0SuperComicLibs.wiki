# 기본 기능
## `NativeClass` 정적 클래스
* 객체의 인스턴스 메모리에 접근
  1. readonly 필드의 값을 수정
  2. 공개되지 않은 필드의 값을 가져오거나 수정
* 메모리 데이터 복사
* 오브젝트의 주소를 가져오기 (고정되지 않음)
* 오브젝트의 주소를 고정하고 가져오기 (일시적으로 고정됨)
* 클래스의 참조 포인터 값을 원본 또는 부모 타입으로 변환
* 구조체의 포인터 값을 원본 타입으로 변환
* 메모리 값 비교
* new 없이 class 생성 Or 복제
* 어떤 형식을 임의의 **공개된 다른 형식**[1]으로 복사  


`[1]  외부 라이브러리가 접근할 수 있는 타입, 필드는 공개되어 있지 않아도 무관`    

********
| 함수명 | 반환 | 인수 | 비고 |
| :------: | :------: | :------ | :------ |
| SizeOf | `uint` | `<T>` | `T`의 전체 크기를 계산합니다 |
| SizeOf | `uint` | `Type` | 전체 크기를 계산합니다 |
| SizeOf_s | `uint` | `Type` | 필드 크기를 계산합니다 |
| GetMethodTable | `PubMethodTable` | `Type` | 메소드 테이블을 가져옵니다 |
| Convert | `To` | `<From, To> : unmanaged`, `ref From` |  |
| Convert | `To` | `<From, To> : unmanaged`, `From` | |
| RefMemory | | `<T>`, `ref T`, `UnsafePointerAction<byte>` | 시작 필드 주소를 가져옵니다 |
| ReadMemory | `byte[]` | `ref T` | 모든 필드 데이터를 읽습니다 |
| ReadMemory | `byte[]` | `ref T`, `uint` | 지정된 위치부터 끝까지 필드 데이터를 읽습니다 |
| ReadMemory | `byte[]` | `ref T`, `uint`, `uint` | 지정된 위치부터 `count`만큼 필드 데이터를 읽습니다 |
| ReadMemoryEx| `UnsafeCLIMemoryData` | `ref T` | 메소드 테이블을 포함하여 모든 필드 데이터를 읽습니다 |
| ReadMemory_s | `byte[]` | `ref T` | 기본 형식과 `string`형식에 대해서 더 안전한 읽기 방법입니다 |
| WriteMemory | | `<T>`, `ref T`, `byte[]` | 새 데이터를 씁니다 |
| WriteMemory | | `<T>`, `ref T`, `byte[]`, `int` | 새 데이터를 지정된 위치부터 씁니다 |
| Memcpy | | `IntPtr`, `int`, `IntPtr`, `int`, `int` | 메모리를 복사합니다 |
| Memcpy | | `void*`, `int`, `void*`, `int`, `int` |  |
| Memcpyff | | `byte*`, `int`, `byte*`, `int`, `int` | 비표준 방법으로 메모리를 복사합니다 |
| CompareTo | `int` | `<T> : struct`, `ref T`, `ref T` | 두 값을 부호를 고려하지 않고 비교합니다 |
| CompareTo | `int` | `<T> : struct`, `T`, `T` |  |
| CompareTo_Signed | `int` | `<T> : struct`, `ref T`, `ref T` | 두 값을 부호를 고려하여 비교합니다 |
| CompareTo_Signed | `int` | `<T> : struct`, `T`, `T` |  |
| MemoryCompareAuto | `int` | `<T>`, `ref T`, `ref T` | 모든 형식에 대해 메모리 비교를 수행합니다 |
| MemoryCompareAuto | `int` | `<T>`, `T`, `T` | |
| ReferenceCompare| `int` | `object`, `object` | 두 참조 형식의 주소 값을 비교합니다 |
| ZeroMem | | `<T>`, `ref T` | 모든 필드 값을 0으로 설정합니다 |
| Duplicate | `NativeInstance<T>` | `<T> : class`, `T` | 참조 형식을 수동 메모리 관리 상태로 복제합니다 |
| InitObj| `NativeInstance<T>` | `<T> : class` | 참조 형식을 수동 메모리 관리 상태로 할당합니다 |
| GetAddress | `IntPtr` | `object` | 주소를 읽습니다 (고정되지 않음) |
| PinnedAddress | | `object`, `Action<IntPtr>` | 주소를 읽습니다 (고정됨) |
| PinnedAddress | | `<T>`, `ref T`, `Action<IntPtr>` |  |
| Copy | | `<TIn, TOut>`, `ref TIn`, `ref TOut` | src 객체의 필드 데이터를 dst 객체로 복사합니다 |

********
## `PointerMethods<T>` 추상 클래스
`NativeClass<T>`와 `NativeStruct<T>`으로 파생되어 있습니다.  
기본 행동을 정의하고 있습니다.  
  
| 함수명 | 반환 | 인수 | 비고 |
| :------: | :------: | :------ | :------ |
| Default | `T` | `void*` | 정의된 기본 행동을 합니다 |
| RefMemory |  | `ref T`, `UnsafePointerAction` | 적절한 방법으로 필드 데이터를 가져옵니다 |
| ~~GetAddr~~ | | | (삭제됨) |
| ~~GetPinnedPtr~~ |  |  | (삭제됨) |

## `NativeClass<T>` 클래스
참조 포인터 값을 `T`형식으로 캐스팅합니다.  
`T`는 `class` 입니다.

| 함수명 | 반환 | 인수 | 비고 |
| :------: | :------: | :------ | :------ |
| Cast | `T` | `void*` | `T`(으)로 캐스팅합니다 |
| Default | `T` | `void*` | `Cast<T>`를 호출합니다 |
| RefMemory |  | `ref T`, `UnsafePointerAction` | 적절한 방법으로 필드 데이터를 가져옵니다 |

  **이 클래스는 상속될 수 없습니다.**  
## `NativeStruct<T>` 클래스
참조 포인터 값을 `T`형식으로 읽습니다.  
`T`는 `struct` 입니다.

| 함수명 | 반환 | 인수 | 비고 |
| :------: | :------: | :------ | :------ |
| Read | `T` | `void*` | 값을 읽습니다 |
| Default | `T` | `void*` | `Read<T>`를 호출합니다 |
| RefMemory |  | `ref T`, `UnsafePointerAction` | 적절한 방법으로 필드 데이터를 가져옵니다 |

  **이 클래스는 상속될 수 없습니다.**  