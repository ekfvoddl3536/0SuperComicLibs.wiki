## `UnsafeCLIMemoryData` 구조체
`BinaryStructureInfo` 클래스를 Init 하는데에 사용됩니다.  
NativeClass.ReadMemoryEx 메소드를 통해 가져올 수 있습니다.  

## `PubMethodTable` 구조체
MethodTable에 액세스할 수 있도록 미리 디자인된 구조체입니다.  
실제 MethodTable의 일부 필드와 1:1 대응시켜놓았습니다.  

### 필드
| 이름 | 형식 | 비고 |
| :-: | :-: | :- |
| Flags1 | `uint` | 상위 16비트, 하위 16비트를 사용하는 공간이라고 알려져있습니다 |
| Size | `uint` | 이 크기는 필드 데이터 크기와 MethodTable 포인터 크기 등을 포함한 현재 객체의 실제 크기입니다 |
| Flags2 | `ushort` | |
| Token | `ushort` | |
| NumVirtualMethods | `ushort` | |
| NumInterfaces | `ushort` | |
| ParentMT | `PubMethodTable*` | 부모 `PubMethodTable`는 현재 객체의 부모 객체에 대한 MethodTable입니다. |
| pEEClass | `IntPtr` | CLR 내부에 구현되어있는 EEClass에 대한 포인터입니다. |


## `NativeFixedObject` 구조체
객체의 메모리를 수동으로 관리하기 위한 구조체입니다.  
할당부터 메모리 해제까지 모두 코딩하셔야 합니다.  
   
### 생성자
| 인수 | 비고 |
| :-: | :- |
| `int` | 지정된 크기로 객체를 생성합니다. |
| `IntPtr`, `int` | 이미 할당되어 있는 HGlobal 포인터를 사용합니다. 가능한 크기도 함께 지정해야 합니다. |
| `IntPtr` | 크기를 알 수 없는 HGlobal 포인터로 생성합니다. 메모리 읽기/쓰기 문제가 발생할 수 있으므로 주의가 필요합니다. |

### 메소드
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| Refval | `ref T` | `<T> : unmanaged`, `int` |  |
| CompareTo | `int` | `NativeFixedObject` | 두 객체의 필드 데이터를 비교합니다. |
| Equals | `bool` | `NativeFixedObject` | 두 객체의 필드 데이터가 같은지 비교합니다. |
| Dispose | | | |

### 속성
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| IsInvalid | `bool` | | 이 객체가 올바르지 않으면 `true` 입니다 |
| Size | `int` | | 이 객체의 크기입니다. 만약 포인터의 길이를 알 수 없는 경우 `-1`입니다 |

## `NativeInstance<T>` 구조체
수동 메모리 관리 상태로 생성될 객체를 보다 안전하게 관리하기 위한 구조체입니다.  
할당은 NativeClass에서 담당하며, 해제는 수동입니다.  
`T`는 `class`입니다.  

### 메소드
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| Dispose | | | |

### 속성
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| IsInvalid | `bool` | | 이 객체가 올바르지 않으면 `true` 입니다 |
| Value | `T` | | 이 객체가 가르키는 `T`를 가져옵니다 |
| Pointer | `byte*` | | 이 객체가 소유하고 있는 포인터를 가져옵니다 |
