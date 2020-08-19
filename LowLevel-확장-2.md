## `NativeProtectData<T>` 클래스
**윈도우 전용**  
`NativeSecureArray<T>`에서 아이디어를 얻었습니다, 이 클래스는 `T`크기 만큼만 보호해주며 보호된 영역에 `T`의 데이터가 저장됩니다.    
`T`는 `unmanaged`입니다.  

### 생성자
| 인수 | 비고 |
| :-: | :- |
| `T` |  |

### 메소드
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| Dispose |  |  |  |

### 속성
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| Value |  | `T` | 새로운 값을 씁니다 |
| Value | `T` |  | 값을 읽습니다 |

### 예제
```csharp
using SuperComicLib.LowLevel
...
NativeProtectData<int> npd = new NativeProtectData<int>(0);
do
{
    npd.Value += 10;
    Console.WriteLine(npd.Value);
}
while (Console.ReadKey().Key != ConsoleKey.Escape);
npd.Dispose();
...
```

  **이 클래스는 상속될 수 없습니다.**   
  

   
----------------------------------------

## `SuperComicLib.Collection` 네임스페이스
### `NativeSecureArray<T>` 클래스
**윈도우 전용**  
이 클래스는 치트엔진과 같은 프로그램이 쉽게 데이터를 읽는 것을 방지해줍니다.  
정적 배열 형식이며, 생성자에서 초기 사이즈를 결정한 이후 변경할 수 없습니다.  
  
인덱서로 접근할 때 잠시 읽을 영역만큼의 보안 규칙을 변경합니다.  
이 짧은 시간동안에는 데이터가 노출되지만, 상시 노출되어있는 배열보다는 훨씬 더 안전합니다.  
  
`T`는 `unmanaged`입니다
### 생성자
| 인수 | 비고 |
| :-: | :- |
| `int` |  |
| `T[]` |  |

### 메소드
| 이름 | 반환 | 인수 | 비고 |
| :-: | :- | :- | :- |
| GetEnumerator | `IEnumerator<T>` |  |  |
| ToArray | `T[]` |  |  |
| CopyTo |  | `N.S.A<T>` | 내부 배열 값을 대상 배열에 복사합니다 |
| Dispose |  |  |  |
  
### 속성
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| Length | `int` |  | 내부 배열의 크기를 가져옵니다 |
| LongLength | `long` |  | 내부 배열의 크기를 가져옵니다 |
| Item | `T` | `int` | `idx` 위치에 있는 값을 읽습니다 |
| Item |  | `int`, `T` | `idx` 위치에 새 값을 씁니다 |

### 예제
```csharp
using SuperComicLib.Collection;
using System;
...
// 크기 10의 int 배열을 초기화 합니다.
NativeSecureArray<int> array = new NativeSecureArray<int>(10);
do
{
    array[0] += 10;
    Console.WriteLine(array[0]);
}
while (Console.ReadKey().Key != ConsoleKey.Escape);
array.Dispose();
...
```
**이 클래스는 상속될 수 없습니다.**  

알아두면 좋은점: `NativeClass`를 이용해 `NativeSecureArray._lpaddr` 주소를 복사해 보안 규칙을 강제로 변경할 수 있습니다.  