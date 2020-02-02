# 기본 기능
## `MethodBodyReader` 클래스
MethodBody의 IL코드를 읽습니다  

| 함수명 | 반환 | 인수 | 비고 |
| :--: | :--: | :-- | :-- |
| 생성자 |  | `MethodBase` |  |
| Read | `T` | `<T> : unmanaged`, `byte*`, `ref int` |  |
| ParseIL |  |  |  |
| GetEditor | `MethodBodyEditor` |  |  |
| ToString | `string` |  |  |
| Dispose |  | `bool` |  |
| Dispose |  |  | 인터페이스 구현 |

## `MethodBodyEditor` 클래스
파싱된 IL코드를 분석하여 코드를 생성하거나 편집합니다.  
만들어진 최종 코드를 Emit합니다.  

| 함수명 | 인수 |
| :--: | :-- |
| WriteIL | `ILGenerator`, `int`, `bool` |
| ModifyDefault | `ILGenerator`, `ILBuffer`, `List<ILBuffer>`, `ref Label`, `ref int`, `ref bool`, `bool`, `int` |
| FixupILCode | `ILBuffer`, `OpCode`, `int`, `bool` |
| ForEach | `ILGenerator`, `Action<ILBuffer>` |
| EmitCode | `ILGenerator`, `IReadOnlyList<ILBuffer>` | 
| MarkExceptionBlock | `ILGenerator`, `ExceptionBlockInfo` |
| Dispose | `bool` |
| Dispose |  |