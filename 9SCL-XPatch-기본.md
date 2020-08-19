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
| ModifyDefault | `ILGenerator`, `ILBuffer`, `List<ILBuffer>`, `Label&`, `int&`, `bool&`, `bool`, `int` |
| FixupILCode | `ILBuffer`, `OpCode`, `int`, `bool` |
| ForEach | `ILGenerator`, `Action<ILBuffer>` |
| EmitCode | `ILGenerator`, `IReadOnlyList<ILBuffer>` | 
| MarkExceptionBlock | `ILGenerator`, `ExceptionBlockInfo` |
| Dispose | `bool` |
| Dispose |  |  
  
| 함수명 | 비고 |
| :-- | :-- |
| WriteIL | 최종 코드를 만들고 ILGenerator에 씁니다 |
| ModifyDefault | 기존 IL코드를 분석하고 편집합니다 |
| FixupILCode | 기존 IL코드를 잘 작동하도록 고칩니다 |
| ForEach | 내부 ILBuffer 배열을 읽으며, 적절한 위치에 DefineLabel 합니다 |

## `ExceptionBlockType` 열거형
예외처리 블록의 종류를 결정합니다.  

| 이름 | 값 | 비고 |
| :--: | :--: | :-- |
| None | `0x00` |  |
| BigBlock | `0x01` | 전체 예외처리 블록 |
| FilterBlock | `0x02` | 필터링된 예외처리 블록 |
| FinallyBlock | `0x04` | `finally` 블록 |
| CatchBlock | `0x08` | `catch` 블록 |
| FaultBlock | `0x10` | MSIL 스트림 예외 오류 블록 |
| End | `0x40` | 블록의 끝 |
| Begin | `0x80` | 블록의 시작 |
  
`ExceptionBlockType.Begin | ExceptionBlockType.CatchBlock`(은)는 `catch {...`를 의미합니다.  
`ExceptionBlockType.End | ExceptionBlockType.FinallyBlock`(은)는 `finally...}`를 의미합니다.  
`Begin`과(와) `End`는 결합될 수 없습니다.  

## `ExceptionBlockInfo` 구조체
예외처리 블록에 대한 정보를 저장합니다.  

| 필드명 | 타입 | 비고 |
| :--: | :-- | :-- |
| blockType | `ExceptionBlockType` | 이 예외처리 블록의 종류입니다 |
| catchType | `Type` | `CatchBlock`에서만 유효합니다 |
  
| 함수명 | 반환 | 인수 | 비고 |
| :--: | :--: | :-- | :-- |
| 생성자 |  | `ExceptionBlockType`, `Type` |  |
| 생성자 |  | `ExceptionBlockType` |  |
| get_IsValid | `bool` |  | 이 예외처리 블록의 종류가 유효한 경우 true 입니다 |
| Equals | `bool` |  | 사용되지 않음, 항상 기본값을 반환합니다 |
| operator == | `bool` | `ExceptionBlockInfo`, `ExceptionBlockInfo` |  |
| operator != | `bool` | `ExceptionBlockInfo`, `ExceptionBlockInfo` |  |

## `ILBuffer` 클래스
파싱된 IL코드 및 피연산자를 저장합니다.  

| 필드명 | 타입 | 비고 |
| :--: | :-- | :-- |
| size_1_codes | `OpCode[]` | `static readonly` |
| size_2_codes | `OpCode[]` | `static readonly` |
| opCode | `OpCode` |  |
| operand | `object` |  |
  
| 함수명 | 반환 | 인수 | 비고 |
| :--: | :--: | :-- | :-- |
| 생성자 |  |  |  |
| Find | `OpCode` | `ushort` |  |
| ILSize | `int` |  | `opCode`의 크기와 `operand`의 크기를 구합니다 |
| Dispose | `bool` |  |  |
| Dispose |  |  |  |