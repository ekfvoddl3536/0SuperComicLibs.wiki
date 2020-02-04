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

## 속성 (Attribute)
### `Prepare`
이 함수는 로딩될 때 호출되어야 함을 나타냅니다.  

| 시그니처 | 비고 |
| :--: | :-- |
| `void ()` | 반환과 인수가 없음 |
| `T ()` | 반환은 무시하므로 상관없음 |

### `RegisterPatchMethod`
이 함수는 동적으로 대상 메서드가 지정되어야 함을 나타냅니다.  

| 시그니처 | 비고 |
| :--: | :-- |
| `TargetMethodInfo ()` | 반환은 `TargetMethodInfo`이며, 인수는 없습니다 |

### `PatchFinalize`
이 함수는 모든 Patch가 끝난 후 호출되어야 함을 나타냅니다.  

| 시그니처 | 비고 |
| :--: | :-- |
| `void ()` | 반환과 인수가 없음 | 

### `TargetMethod`
이 함수는 어떤 대상을 패치해야 한다는 것을 나타냅니다.  
  

## 델리게이트 (Delegate)
* `void PrepareMethodExample()`
* `TargetMethodInfo RegisterPatchMethodExample()`
* `void ILOnlyPatcherExample(ILGenerator, MethodBase, int, bool)`


## 구조체 (Struct)
### `PublicPathInfo`

| 함수명 | 반환 | 인수 |
| :--: | :--: | :-- |
| Add |  | `MethodBase`, `MethodInfo`, `PatchMode` |
| TryAdd |  | `MethodInfo` |
| TryAdd |  | `Type[]` |
| PatchAll | `List<DynamicMethod>` |  |
| Dispose |  |  |
| Equals | `bool` | `object` |
| GetHashCode | `int` |  |
| operator == | `bool` | `PublicPatchInfo`, `PublicPatchInfo` |
| operator != | `bool` | `PublicPatchInfo`, `PublicPatchInfo` |
  
| 함수명 | 비고 |
| :--: | :-- |
| Add | 새 패치를 예약합니다 |
| TryAdd | 새 패치를 예약합니다 |
| PatchAll | 예약된 모든 패치를 진행합니다 |
| Dispose | 사용된 리소스를 모두 해제합니다 |
| Equals | 사용되지 않음, 기본값을 반환합니다 |
| GetHashCode | 사용되지 않음, 기본값을 반환합니다 |
| operator == | 사용되지 않음, 기본값을 반환합니다 |
| operator != | 사용되지 않음, 기본값을 반환합니다 |


## `MethodPatch` 정적 클래스
| 함수명 | 반환 | 인수 | 비고 |
| :--: | :--: | :-- | :-- |
| Load | `PublicPathInfo` | `Type[]` | 지정한 타입으로 부터 로딩을 시도합니다 |
| Load | `PublicPathInfo` | `Assembly` | 지정한 Assembly의 Type[]을 읽고 로딩을 시도합니다 |
| Empty | `PublicPathInfo` |  | 빈 PublicPathcInfo 를 반환합니다, 패치는 수동으로 추가해야합니다 |