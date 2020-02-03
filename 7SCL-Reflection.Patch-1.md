## `SuperComicLib.Reflection.Patch` 네임스페이스
## 열거형 (Enum)
### `PatchMode`
Patch 종류를 결정합니다.    

| 이름 | 값 | 비고 |
| :--: | :--: | :-- |
| None | `0x00` |  | 
| Prefix | `0x01` | 대상 함수를 실행하기 전, 실행되어야 합니다 |
| Postfix | `0x02` | 대상 함수가 실행된 후, 실행되어야 합니다 |
| Replace | `0x03` | 대상 함수를 대체합니다, Prefix 및 Postfix에 영향을 줍니다 |
| ILOnly | `0x04` | 다른 값과 함께 사용되어야 하며, 직접 IL코드를 작성해야합니다 |
  
| 이름 | 약식 표현 | 비고 |
| :--: | :--: | :-- |
| Prefix | `Pr` |  |
| Postfix | `Ps` |  |
| Replace | `Re` |  |
| ILOnly | `_L` | 예) `Pr_L` |

## 구조체 (Struct)
### `TargetMethodInfo`
런타임때 지정하는 패치 대상 메서드의 정보입니다.  

| 필드명 | 타입 |
| :--: | :--: |
| oldMethod | `MethodBase` |
| newMethod | `MethodInfo` |
| mode | `PatchMode` |

| 함수명 | 인수 | 비고 |
| :--: | :-- | :-- |
| 생성자 | `MethodBase`, `MethodInfo`, `PatchMode` |  |
| 생성자 | `MethodBase`, `MethodInfo` | 기본값 `PatchMode.Replace`가 사용됩니다 |

## 속성 (Attribute)
### `Prepare`
이 함수는 어셈블리가 로딩될 때 호출되어야 함을 나타냅니다.  

| 시그니처 | 대리자 형식 | 비고 |
| :--: | :--: | :-- |
| `void ()` | `Action` | 반환과 인수가 없음 |
| `T ()` | `Func<T>` | 반환은 무시하므로 상관없음 |

### `PatchFinalize`
이 함수는 모든 Patch가 끝난 후 호출되어야 함을 나타냅니다.  

| 시그니처 | 대리자 형식 | 비고 |
| :--: | :--: | :-- |
| `void ()` | `Action` | 반환과 인수가 없음 | 

### `RegisterPatchMethod`
이 함수는 패치 대상 함수를 런타임때 수동으로 지정해야 함을 나타냅니다.  

| 시그니처 | 대리자 형식 | 비고 |
| :--: | :--: | :-- |
| `TargetMethodInfo ()` | `Func<TargetMethodInfo>` | 반환 타입은 `TargetMethodInfo`임 | 

### `TargetMethod`
이 함수는 어떤 대상을 패치해야 한다는 것을 나타냅니다.  
  
| 시그니처 | 지원됨 | 비고 |
| :-- | :-- | :-- |
| `void (...)` | `Pr`, `Ps` |  |
| `bool (...)` | `Pr` | `false`가 반환되면 원래 함수 실행을 건너뜁니다 |
| `<same original>` | `Re` |  |
| `void (ILGenerator, MethodBase, int, bool, bool)` | `Pr_L`, `Ps_L`, `Re_L` | ILOnly 전용 |


## 델리게이트
* `void PrepareMethodExample()`
* `TargetMethodInfo RegisterPatchMethodExample()`
* `void ILOnlyPatcherExample(ILGenerator, MethodBase, int, bool, bool)`
## 클래스
### `MethodPatch`
함수를 패치합니다