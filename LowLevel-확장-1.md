# 확장 기능
## `BinaryStructureInfo` 클래스
어떤 오브젝트의 원본 메모리를 `this 포인터`와 `필드 데이터`로 분리하여 저장합니다.  
사용자는 `Cast<T>`, `Read<T>`, `Write<T>` 와 같은 함수를 이용해 쉽게 필드 데이터를 읽거나 쓸 수 있습니다.  
이 외 고급 사용자를 위해 포인터 작업등을 지원합니다.  
  
  수정된 데이터는 `ToArray` 함수로 가져와 원본 메모리에 다시 써야 적용됩니다.  

### 생성자
| 인수 | 비고 |
| :-: | :- |
| `UnsafeCLIMemoryData` |  |

### 메소드
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| ToArray | `byte[]` |  | 내부 바이트 배열을 반환합니다 |
| FixedPointer |  | `UnsafePointerAction<byte>` | 내부 바이트 배열의 포인터를 만듭니다 |
| ReadBytes | `byte[]` | `int`, `int` | `idx`부터 `count`만큼 읽고 반환합니다 |
| WriteBytes |  | `int`, `byte[]` | `bytes`의 값을 씁니다 |
| Read | `T` | `<T> : struct`, `int` | `T`형식으로 데이터를 읽습니다 |
| Ref | `ref T` | `<T> : unmanaged`, `int` | `unmanaged T`형식으로 데이터를 읽고, ref 형식으로 반환합니다 |
| Cast | `T` | `<T> : class`, `int` | `IntPtr.Size`만큼 읽고, `T`로 캐스팅합니다 |
| Write |  | `<T> : struct`, `T`, `int` | 값 `T`를 `idx`위치부터 씁니다 |
| Write |  | `<T> : struct`, `ref T`, `int` |  |
| WriteRefval |  | `object value`, `int` | 참조 값의 주소를 기록합니다  |
| Dispose |  |  |  |

### 속성
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| Length | `int` |  | 내부 바이트 배열의 길이를 가져옵니다 |
| Syncblock | `IntPtr` |  | |
| TypeHandle | `IntPtr` |  | |
| Blank | `IntPtr` |  | |
| Item | `ref byte` | `int` | 내부 바이트 배열의 `idx`위치를 `ref` 참조 반환 합니다. |

### 예제
```csharp
...
using SuperComicLib.LowLevel;

static class Program 
{
    struct CustomType1 { public readonly int value; }

    static void Main(string[] args)
    {
        var temp = new CustomType1();
        var info = new BinaryStructureInfo(NativeClass.ReadMemory(ref original));
        info.Write<ushort>(ushort.MaxValue, 1);
        NativeClass.WriteMemory(ref temp, info.ToArray()); // temp.value 값이 16776960으로 변경됨
        /*
        CustomType1이 class 인 경우, 디버거가 여기서부터 더 이상 temp를 읽을 수 없게 됩니다. 
        하지만, temp가 삭제된 것은 아니므로 문제없이 계속 사용하실 수 있습니다.

        ---- 2020. 01. 24 추가 ----
        초반 IntPtr.Size 만큼 쓰지 않고, 필드 데이터만 기록하면 디버거가 정상적으로 temp를 읽습니다

        ---- 2020. 07. 10 추가 ----
        현재 #(2020. 01. 24) 문제는 해결되었습니다. 초반 IntPtr.Size 영역인 Method Table 포인터에 어떤 값도 새로 쓰지 않습니다
        */
        int x = temp.value; // 디버거로 확인
        System.Console.Write(temp.value);
        info.Dispose(); // 사용이 끝나면 반드시 Dispose 호출
    }
}
```

**이 클래스는 상속될 수 없습니다.**   

----------------------------------------------------------


    
## `NativeHeapMgr` 클래스
**윈도우 전용**  
새 가상 메모리를 할당하고, 사용자가 직접 관리합니다.  
이 영역에 참조를 기록하는 것은 매우 위험하므로 가급적 `unmanaged`타입만 저장하시길 바랍니다.  
  
### 생성자
| 인수 | 비고 |
| :-: | :- |
| `int` |  |
| `long` |  |

### 메소드
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| ReadValue | `T` | `<T> : unmanaged`, `int` | `offset`부터 데이터를 읽습니다 |
| WriteValue | `T` | `<T> : unmanaged`, `int`, `T` | `offset`위치에 데이터를 씁니다 |
| ReadAddrs | `T` | `<T> : class`, `int` | `offset`위치에 기록된 주소를 읽어 `T`로 캐스팅 합니다 |
| WriteAddrs |  | `int`, `object` | `offset`위치에 `value`의 참조 주소를 씁니다 |
| SetBlock |  | `int`, `byte[]` | `offset`위치에 `datas`를 씁니다 |
| ReadBlock | `byte[]` | `int`, `int` | 내부 메모리 데이터를 읽습니다 |
| Free |  | `int`, `int` | 내부 메모리 데이터를 `null`로 만듭니다 |
| MemoryBlock | `byte*` |  | 내부 포인터를 `byte*`(으)로 캐스팅합니다 |
| AsPointer | `T*` | `<T> : unmanaged` | 내부 포인터를 `T*`(으)로 캐스팅합니다 |
| AsPointer | `T*` | `<T> : unmanaged`, `int` |  |
| ToIntPtr | `IntPtr` |  | 내부 포인터 값을 `IntPtr`(으)로 읽습니다 |
| Protect | `P.S.H.R` |  | 내부 메모리에 액세스하는 행위 자체를 방어합니다 |
| Readonly | `R.N.S.H.R` |  | 내부 메모리를 읽기 전용으로 만듭니다 |
| Dispose |  |  |  |

### 속성
| 이름 | 반환 | 인수 | 비고 |
| :-: | :-: | :- | :- |
| Item | `byte*` | `int` | 내부 포인터를 `byte*`(으)로 캐스팅합니다 |
| Size | `int` |  | 할당된 크기를 `Int32`로 반환합니다 |
| LongSize | `long` |  | 할당된 크기를 `Int64`로 반환합니다 |

#### 예제 1
```csharp
...using SuperComicLib.LowLevel;

static class Program
{
    // 이 형식은 nullable 값을 소유하고 있으므로 WriteValue를 사용할 수 없습니다.
    unsafe struct ErrorType { public string value; }

    // WriteValue 사용가능
    unsafe struct CustomType { public int value; }

    static void Main(string[] args)
    {
        // 1024 바이트 예약 및 확정
        NativeHeapMgr mgr = new NativeHeapMgr(1024);
        mgr.WriteValue(16, new CustomType { Value1 = 20 });
        var temp = mgr.ReadValue<CustomType>(16);
        mgr.Dispose();
    }
}
```
#### 예제 2
```csharp
...using SuperComicLib.LowLevel;

public class CustomType {...};

static class Program
{
    // 이 형식은 Program이(가) 공개된 형식이 아니므로 NativeHeapMgr에서 읽을 수 없습니다.
    public class ErrorType {...}

    static void Main(string[] args)
    {
        // 16 바이트 예약 및 확정
        NativeHeapMgr mgr = new NativeHeapMgr(16);
        mgr.WriteAddrs(0, new CustomType(...));
        // GC를 호출할 때 '작은 개체 압축'옵션을 true로 하면 Fatal 오류가 발생합니다.
        // GC.Collect(GC.MaxGeneration, GCCollectionMode.Forced, true, true);
        var temp = mgr.ReadAddrs<CustomType>(0);
        mgr.Dispose();
    }
}
```  

  **이 클래스는 상속될 수 없습니다.**  