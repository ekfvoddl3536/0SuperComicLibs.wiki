# 확장 기능
## `BinaryStructureInfo` 클래스
어떤 오브젝트의 원본 메모리를 `this 포인터`와 `필드 데이터`로 분리하여 저장합니다.  
사용자는 `Cast<T>`, `Read<T>`, `Write<T>` 와 같은 함수를 이용해 쉽게 필드 데이터를 읽거나 쓸 수 있습니다.  
이 외 고급 사용자를 위해 포인터 작업등을 지원합니다.  
  
  수정된 데이터는 `ToArray` 함수로 가져와 원본 메모리에 다시 써야 적용됩니다.  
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
        */
        int x = temp.value; // 디버거로 확인
        System.Console.Write(temp.value);
        info.Dispose(); // 사용이 끝나면 반드시 Dispose 호출
    }
}
```
**이 클래스는 상속될 수 없습니다.**
## `NativeHeapMgr` 클래스
새 가상 메모리를 할당하고, 사용자가 직접 관리합니다.  
이 영역에 참조를 기록하는 것은 매우 위험하므로 가급적 `unsafe struct`타입만 저장하시길 바랍니다.  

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
    }
}
```  

  **이 클래스는 상속될 수 없습니다.**
## `SuperComicLib.Collection` 네임스페이스
### `NativeSecureArray<T>` 클래스
이 클래스는 치트엔진과 같은 프로그램이 쉽게 데이터를 읽는 것을 방지해줍니다.  
정적 배열 형식이며, 생성자에서 초기 사이즈를 결정한 이후 변경할 수 없습니다.  

인덱서로 접근할 때 잠시 읽을 영역만큼의 보안 규칙을 변경합니다.  
이 짧은 시간동안에는 데이터가 노출되지만, 상시 노출되어있는 배열보다는 훨씬 더 안전합니다.  
  
  
`NativeClass`를 이용해 `NativeSecureArray._lpaddr` 주소를 복사해 보안 규칙을 강제로 변경할 수 있습니다.  
즉, 100% 안전하다고 보장할 수는 없다는 것입니다.  

**unmanaged 타입만 지원합니다**  
```csharp
using SuperComicLib.Collection;
using System;

...
NativeSecureArray<int> array = new NativeSecureArray<int>(1);
do
{
    array[0] += 10;
    Console.WriteLine(array[0]);
}
while (Console.ReadKey().Key != ConsoleKey.Escape);
...
```
**이 클래스는 상속될 수 없습니다.**