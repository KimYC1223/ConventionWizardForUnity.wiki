# 🧙‍♂️ C# Code Convention Guide

| 컨벤션 버전 | 마지막 수정일 | 마지막 수정자                             |
|:-----------:|:-------------:|:-----------------------------------------:|
| `1.0.0`     | 2024.04.23    | [KimYC1223](https://kimyc1223.github.io/) |

이 컨벤션은 Unity Lint Wizard 내부에서 사용되는 컨벤션 지침이며,  C# 코드에 대한 기본 스타일입니다. 

이 가이드는 절대적인 것이 아닌, 가능하면 지켜야 하는 지침임을 명심하세요.

> 💡 **컨벤션은 팀원들의 의사 소통에 의해 얼마든지 변경될 수 있습니다.**

<br>

# 🚗 INDEX

### 💠 **[1. Naming rules](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-naming-rules-1)**

- [1-1. Pascal Case 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-1-pascal-case-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)
- [1-2. camelCase 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-2-camelcase-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)
- [1-3. SCREAMING_SNAKE_CASE 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-3-screaming_snake_case-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)
- [1-4. 줄임말 단어 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-4-%EC%A4%84%EC%9E%84%EB%A7%90-%EB%8B%A8%EC%96%B4-%EA%B7%9C%EC%B9%99---must-)
- [1-5. 합성 단어 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-5-%ED%95%A9%EC%84%B1-%EB%8B%A8%EC%96%B4-%EA%B7%9C%EC%B9%99---must-)
- [1-6. 특수 단어 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-6-%ED%8A%B9%EC%88%98-%EB%8B%A8%EC%96%B4-%EA%B7%9C%EC%B9%99---should-)
- [1-7. 인터페이스 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-7-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)
- [1-8. 클래스 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-8-%ED%81%B4%EB%9E%98%EC%8A%A4-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)
- [1-9. 메서드 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-9-%EB%A9%94%EC%84%9C%EB%93%9C-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)
- [1-10. 변수 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-1-10-%EB%B3%80%EC%88%98-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)

### 💠 [2. File & Directory Rules](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-2-file--directory-rules-1)

- [2-1. 파일 및 디렉토리 네이밍 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-2-1-%ED%8C%8C%EC%9D%BC-%EB%B0%8F-%EB%94%94%EB%A0%89%ED%86%A0%EB%A6%AC-%EB%84%A4%EC%9D%B4%EB%B0%8D-%EA%B7%9C%EC%B9%99---must-)
- [2-2. 동일 이름 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-2-2-%EB%8F%99%EC%9D%BC-%EC%9D%B4%EB%A6%84-%EA%B7%9C%EC%B9%99---should-)
- [2-3. 단일 파일, 단일 클래스 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-2-3-%EB%8B%A8%EC%9D%BC-%ED%8C%8C%EC%9D%BC-%EB%8B%A8%EC%9D%BC-%ED%81%B4%EB%9E%98%EC%8A%A4-%EA%B7%9C%EC%B9%99---should-)

### 💠 [3. Organization Rules](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-3-organization-rule)

- [3-1. 예약어 순서 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-3-1-%EC%98%88%EC%95%BD%EC%96%B4-%EC%88%9C%EC%84%9C-%EA%B7%9C%EC%B9%99---must-)
- [2-2. using 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-3-2-using-%EA%B7%9C%EC%B9%99---must-)
- [2-3. 클래스 내부 배치 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-3-3-%ED%81%B4%EB%9E%98%EC%8A%A4-%EB%82%B4%EB%B6%80-%EB%B0%B0%EC%B9%98-%EA%B7%9C%EC%B9%99---must-)

### 💠 [4. Whitespace Rules](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-4-whitespace-rule)

- [4-1. 인덴트 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-4-1-%EC%9D%B8%EB%8D%B4%ED%8A%B8-%EA%B7%9C%EC%B9%99---must-)
- [4-2. 최대 문자 길이 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-4-2-%EC%B5%9C%EB%8C%80-%EB%AC%B8%EC%9E%90-%EA%B8%B8%EC%9D%B4-%EA%B7%9C%EC%B9%99---must-)
- [4-3. 중괄호 줄바꿈 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-4-3-%EC%A4%91%EA%B4%84%ED%98%B8-%EC%A4%84%EB%B0%94%EA%BF%88-%EA%B7%9C%EC%B9%99---must-)
- [4-4. 한줄이어도 중괄호 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-4-4-%ED%95%9C-%EC%A4%84%EC%9D%B4%EC%96%B4%EB%8F%84-%EC%A4%91%EA%B4%84%ED%98%B8-%EA%B7%9C%EC%B9%99---should-)

### 💠 [5. Annotation Rule](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-5-annotation-rule-1)

- [5-1. 주석 의무 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-5-1-%EC%A3%BC%EC%84%9D-%EC%9D%98%EB%AC%B4-%EA%B7%9C%EC%B9%99---should-)
- [5-2. 클래스 주석 추가 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-5-2-%ED%81%B4%EB%9E%98%EC%8A%A4-%EC%A3%BC%EC%84%9D-%EC%B6%94%EA%B0%80-%EA%B7%9C%EC%B9%99---must-)
- [5-3. 변수 주석 및 메서드 주석 추가 규칙](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-5-3-%EB%B3%80%EC%88%98-%EC%A3%BC%EC%84%9D-%EB%B0%8F-%EB%A9%94%EC%84%9C%EB%93%9C-%EC%A3%BC%EC%84%9D-%EC%B6%94%EA%B0%80-%EA%B7%9C%EC%B9%99---should-)

### 💠 [6. Extra Rule](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-extra-rule-1)

- [6-1. bool 변수를 사용할 때는, `==` 을 생략하지 않습니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-1-bool-%EB%B3%80%EC%88%98%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%A0-%EB%95%8C%EB%8A%94--%EC%9D%84-%EC%83%9D%EB%9E%B5%ED%95%98%EC%A7%80-%EC%95%8A%EC%8A%B5%EB%8B%88%EB%8B%A4---should-)
- [6-2. if-else 구문에서, 예외처리부터 적도록 합니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-2-if-else-%EA%B5%AC%EB%AC%B8%EC%97%90%EC%84%9C-%EC%98%88%EC%99%B8%EC%B2%98%EB%A6%AC%EB%B6%80%ED%84%B0-%EC%A0%81%EB%8F%84%EB%A1%9D-%ED%95%A9%EB%8B%88%EB%8B%A4---must-)
- [6-3. 간단해진 객체 초기화 방식을 사용합니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-3-%EA%B0%84%EB%8B%A8%ED%95%B4%EC%A7%84-%EA%B0%9D%EC%B2%B4-%EC%B4%88%EA%B8%B0%ED%99%94-%EB%B0%A9%EC%8B%9D%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%A9%EB%8B%88%EB%8B%A4---must-)
- [6-4. 간단한 대리자 호출 방식을 사용합니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-4-%EA%B0%84%EB%8B%A8%ED%95%9C-%EB%8C%80%EB%A6%AC%EC%9E%90-%ED%98%B8%EC%B6%9C-%EB%B0%A9%EC%8B%9D%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%A9%EB%8B%88%EB%8B%A4---must-)
- [6-5. `var` 키워드를 적절하게 사용합니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-5-var-%ED%82%A4%EC%9B%8C%EB%93%9C%EB%A5%BC-%EC%A0%81%EC%A0%88%ED%95%98%EA%B2%8C-%EC%82%AC%EC%9A%A9%ED%95%A9%EB%8B%88%EB%8B%A4---should-)
- [6-6. 함수 파라미터의 의미가 명확히 전달되도록 해야 합니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-6-%ED%95%A8%EC%88%98-%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0%EC%9D%98-%EC%9D%98%EB%AF%B8%EA%B0%80-%EB%AA%85%ED%99%95%ED%9E%88-%EC%A0%84%EB%8B%AC%EB%90%98%EB%8F%84%EB%A1%9D-%ED%95%B4%EC%95%BC-%ED%95%A9%EB%8B%88%EB%8B%A4---should-)
- [6-7. 메서드 / 생성자 / 연산자가 한 줄일 경우, 식 본문을 사용합니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-7-%EB%A9%94%EC%84%9C%EB%93%9C--%EC%83%9D%EC%84%B1%EC%9E%90--%EC%97%B0%EC%82%B0%EC%9E%90%EA%B0%80-%ED%95%9C-%EC%A4%84%EC%9D%BC-%EA%B2%BD%EC%9A%B0-%EC%8B%9D-%EB%B3%B8%EB%AC%B8%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%A9%EB%8B%88%EB%8B%A4---should-)
- [6-8. 속성 / 접근자 / 람다식에 식 본문을 사용합니다.](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98#-6-8-%EC%86%8D%EC%84%B1--%EC%A0%91%EA%B7%BC%EC%9E%90--%EB%9E%8C%EB%8B%A4%EC%8B%9D%EC%97%90-%EC%8B%9D-%EB%B3%B8%EB%AC%B8%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%A9%EB%8B%88%EB%8B%A4---should-)

<br><br>

---

<br><br>

## 💠 1. **Naming rules**

네이밍 규칙은 대부분 [Microsoft’s C# naming guidelines](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/naming-guidelines)을 따릅니다.

<br>

### 🔶 1-1. Pascal Case 네이밍 규칙 [ 🚨 MUST ]

클래스, 메서드, Enumeration, `public` 필드 & 프로퍼티 이름은 `PascalCase` 를 사용합니다.

<br>

### 🔶 1-2. camelCase 네이밍 규칙 [ 🚨 MUST ]

로컬 변수 이름, 파라미터, `private`, `protected`, `internal`, `protected Internal` 필드와 프로퍼티 이름은

`camelCase`를 사용합니다.

<br>

### 🔶 1-3. SCREAMING_SNAKE_CASE 네이밍 규칙 [ 🚨 MUST ]

enum, 상수 이름은 `SCREAMING_SNAKE_CASE`를 사용합니다.

<br>

### 🔶 1-4. 줄임말 단어 규칙 [ 🚨 MUST ]

약어 (Abbreviation) 의 경우, 

- `PascalCase`로 쓸 땐 모두 대문자로 사용합니다. ( ex. `MyUIManager` )
- `camelCase`로 처음에 쓸 땐 모두 소문자로 사용합니다. ( ex. `uiManager`)
- `camelCase`로 중간에 쓸 땐 모두 대문자로 사용합니다. ( ex. `myUIManager`)

아래는 코드 작성 시 주로 사용되는 약어 규칙입니다. 

| 예시 | 예시 | 예시 | 예시 | 예시 | 예시 | 예시 | 예시 | 예시 | 예시 | 예시 | 예시 |
|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|:----|
| `FPS` | `AI` | `HUD` | `HTTPS` | `API` | `HTTP` | `UI` | `UX` | `HTML` | `DNS` | `GUI` | `JSON` |
| `VR` | `AR` | `NPC` | `CMD` | `FPT` | `SSH` | `CSV` | `IDE` | `AJAX` | `URI` | `URL` | `SQL` |
| `DLSS` | `LAN` | `WAN` | | | | | | | | | |

<br>

### 🔶 1-5. 합성 단어 규칙 [ 🚨 MUST ]

두 단어가 합쳐진 합성어의 경우, 한 단어로 취급해 **중간 단어를 대문자로 쓰지 않습니다.**

즉, 제한 시간 안에 해결하지 못한 상황을 뜻하는 "타임 아웃"을 PascalCase로 작성할 경우, 

`TimeOut` 이 아니라 `Timeout` 으로 작성합니다.

> 🔑 단어를 생각했을 때, 하나의 개념이면 한 단어로 취급한다고 생각하면 됩니다.

아래는 코드작성 시 주로 사용되는 합성 단어 규칙입니다. 

더 생각나는 것이 있다면 아래 문단에 추가해주시길 바랍니다!

| 예시 | 예시 | 예시 | 예시 | 예시 | 예시 |
|:----|:----|:----|:----|:----|:----|
| `Timeout` | `Login` | `Logout` | `Webhook` | `Webview` | `Backup` |
| `Frontend` | `Backend` | `Popup` | `Backdoor` | `Deadlock` | `Sandbox` |
| `Mockup` | `Malware` | `Spamware` | `Network` | | |

<br>

### 🔶 1-6. 특수 단어 규칙 [ ⚠ SHOULD ]

`P2P` *(peer-to-peer)* 와 같은 단어들도 하나의 단어로 취급합니다.

> 🔑 단어를 생각했을 때, 하나의 개념이면 한 단어로 취급한다고 생각하면 됩니다.

아래는 코드작성 시 주로 사용되는 합성 단어 규칙입니다. 

더 생각나는 것이 있다면 아래 문단에 추가해주시길 바랍니다!

| 단어 | camelCase | PascalCase | SCREAMING_SNAKE_CASE |
| --- | --- | --- | --- |
| P2P | testP2P / p2pTest | TestP2P / P2PTest | P2P |
| PvP | testPvP / pvpTest | TestPvP / PvPTest | PVP |
| PvE | testPvE / pveTest | TestPvE / PvETest | PVE |
| IoT | testIoT / iotTest | TestIoT / IoTTest | IOT |
| VoIP | testVoIP / voipTest | TestVoIP / VoIPTest | VOIP |

<br>

### 🔶 1-7. 인터페이스 네이밍 규칙 [ 🚨 MUST ]

인터페이스의 이름은 `I`로 시작해야 합니다. ( ex. `IPlayableObject` )

<br>

### 🔶 1-8. 클래스 네이밍 규칙 [ 🚨 MUST ]

클래스는 명사로 작성해야 합니다. ( ex. `VersionChecker` )

<br>

### 🔶 1-9. 메서드 네이밍 규칙 [ 🚨 MUST ]

메서드는 동사로 작성해야 합니다. ( ex. `CheckID` )

<br>

### 🔶 1-10. 변수 네이밍 규칙 [ 🚨 MUST ]

변수 이름은 짧지만 의미가 있어야 합니다.

즉, 변수명만 봐도 사용한 이유를 알 수 있게 지어야 합니다. ( ex. `playerName` )

특정 상태를 나타내는 bool 타입 변수는 `is` 로 시작해야 합니다. ( ex. `isRecordable` )

특정 값을 가지고 있는지 기억하는 bool 타입 변수는 `has` 로 시작해야 합니다. ( ex. `hasKey` )

`is`와 `has`룰 동시에 쓰지 않도록 한다. (ex. `isHasKey`)

<br>

---

## 💠 2. File & Directory Rules

<br>

### 🔶 2-1. 파일 및 디렉토리 네이밍 규칙 [ 🚨 MUST ]

파일 이름과 디렉토리 이름은 `PascalCase` 를 사용합니다. ( ex. `MyClass.cs` )

<br>

### 🔶 2-2. 동일 이름 규칙 [ ⚠ SHOULD ]

가능한 경우 파일 이름은 파일의 기본 클래스 이름과 동일해야 합니다 ( ex. `MyClass.cs` )

<br>

### 🔶 2-3. 단일 파일, 단일 클래스 규칙 [ ⚠ SHOULD ]

일반적으로 파일당 하나의 코어 클래스를 선호합니다.

<br>

---

## 💠 3. Organization Rule

<br>

### 🔶 3-1. 예약어 순서 규칙 [ 🚨 MUST ]

예약어는 다음 순서로 적어야 합니다. `public` > `protected` > `internal` > `private` > `new` > `abstract`  > `virtual` > `override` > `sealed` > `static` > `readonly` > `extern` > `unsafe` > `volatile` > `async` > `자료형`

(ex. `public static readonly int value` )

<br>

### 🔶 3-2. using 규칙 [ 🚨 MUST ]

네임스페이스 `using`선언은 네임스페이스 밖에, 그리고 맨 위에 위치해야 합니다.

또한,  프로젝트와 관련된 네임 스페이스는 파일의 최상단에 작성해야 하며, 

기존 using 구문과 한 칸 띄워서 구분하도록 합니다.

또한 기존 using 구문은 `System`이 제일 상단에, `Unity`관련이 그 다음, 나머지 using 구문이 맨 밑에 오도록 작성합니다.

``` cs
using MyGame.Common;
using MyGame.Network;

using System.IO;
using System.Collections;
using UnityEngine;
using TMPro;

namespace MyGame.Logic
{
    public class MyClass
    {
        // 중략
    }
}
```

<br>

### 🔶 3-3. 클래스 내부 배치 규칙 [ 🚨 MUST ]

클래스 내부의 구성은 다음 순서로 작성하는 것을 원칙으로 합니다.

**내부 클래스** > **enum** > **Delegate** > **Event** > **Static, const, readonly 필드** > **클래스 멤버 필드** > **생성자 및 종료자** > **메서드**

또한 각 내부 구성마다, 접근 제한자에 따라서는 다음 순서로 작성하는 것을 원칙으로 합니다.

`public` > `internal` > `protected internal` > `protected` > `private`

<br>

---

## 💠 4. Whitespace Rule

<br>

### 🔶 4-1. 인덴트 규칙 [ 🚨 MUST ]

인덴트는 Tab 대신 Space를 사용하며, 한 번 들여쓰기에 4칸의 공백을 사용합니다.

<br>

### 🔶 4-2. 최대 문자 길이 규칙 [ 🚨 MUST ]

가독성의 이유로 한 줄에는 최대 130글자만 적도록 합니다. ( 공백 포함 )

<br>

### 🔶 4-3. 중괄호 줄바꿈 규칙 [ 🚨 MUST ]

중괄호를 열기 전, 줄바꿈을 합니다.

``` cs
public class MyClass 
{
        // 줄바꿈을 합니다
}
```

<br>

### 🔶 4-4. 한 줄이어도 중괄호 규칙 [ ⚠ SHOULD ]

중괄호를 선택적으로 사용 할 수 있는 경우에도, 중괄호를 사용합니다.

``` cs
if (isValid == false)
{
    DoSomething();
}
```

<br>

---

## 💠 5. Annotation Rule

<br>

### 🔶 5-1. 주석 의무 규칙 [ ⚠ SHOULD ]

클래스, 메서드, 변수에는 주석을 작성하는 것을 기본 원칙으로 합니다.

<br>

### 🔶 5-2. 클래스 주석 추가 규칙 [ 🚨 MUST ]

클래스에는 해당 클래스를 설명하는 주석을 작성해야 합니다. 

클래스 주석은 [XML 주석](https://learn.microsoft.com/ko-kr/dotnet/csharp/language-reference/xmldoc/recommended-tags)을 사용합니다. XML주석은 슬래시 3개 ( `///` ) 를 사용해서 작성합니다.

아래 예시를 참고하시면 됩니다.

``` cs
namespace MyGame
{
    ///================================================================================
    ///
    ///  My Test Class
    ///  ------------------------------------------------------------------------------
    ///  <summary>
    ///  이 클래스는 예시를 들기 위해 작성한 클래스입니다.<br />
    ///  다른 클래스를 참조할 때는 <see cref="MyOtherClass"/> 이렇게 쓰세요
    ///  </sumarry>
    ///
    ///================================================================================
    public class MyTestClass
    {
        // 중략
    }
}
```

클래스 주석은 가능하다면, 띄어쓰기 2칸으로 시작해주세요.

<br>

### 🔶 5-3. 변수 주석 및 메서드 주석 추가 규칙 [ ⚠ SHOULD ]

멤버 변수의 주석은 다음은 양식으로 작성합니다. 접근 제한자간 양식이 다름에 유의하세요.

``` cs
/// <summary>
/// public, internal은 XML 주석을 사용허세요
/// </summary>
public int PublicValue = 10;

private int privateValue = 5;      // 그 외에는 일반 주석을 사용하세요

///=====================================================================================
/// <summary>
/// 이런식으로 설명을 적으시면 됩니다.
/// </summary>
/// <param name="input">파라미터에 대한 설명을 적으세요</param>
/// <returns>리턴 값에 대한 설명을 적으세요</returns>
/// <remarks>메서드는 XML 주석을 사용하세요</remarks>
///=====================================================================================
public int PublicMethod(string input)
{
    // 중략
}

///=====================================================================================
///  메서드는 Private이라도 XML주석을 사용해야하지만, <summary>등은 적지 않아도 됩니다.
///=====================================================================================
public int PrivateMethod(string input)
{
    // 중략
}
```

<br>

---

## 💠 6. Extra Rule

<br>

### 🔶 6-1. bool 변수를 사용할 때는, `==` 을 생략하지 않습니다. [ ⚠ SHOULD ]

! 가 작아서 잘 보이지 않을 수 있기 때문에, 가독성을 위해 `==`는 생략하지 않습니다.

그리고, 가능하다면 `!=` 대신 `==` 를 사용하도록 합니다.

``` cs
if( !isLoaded )
{
   // 사용하지 않는 컨벤션
}

if( isLoaded == false)
{
   // 올바른 컨벤션
}
```

<br>

### 🔶 6-2. if-else 구문에서, 예외처리부터 적도록 합니다. [ 🚨 MUST ]

코드를 읽다보면 아래와 같은 상황을 마주할 때가 있습니다.

``` cs
var data = GetData();

if( data != null )
{
    // ~~~
    // 가져온 data를 처리하는 부분 (중략)
    // ~~~
}
else 
{
        // 예외 처리하는 부분 (중략)
}
```

이 때, data를 처리하는 부분이 매우 길어질 경우, 

처리하는 부분이 끝나고 else를 만나게 된다면 어떤  조건의 else 인지 헷갈리게 될 수 있습니다. 

따라서 가능하다면 아래처럼, 

상대적으로 길이가 짧을 것으로 판단되는 예외 처리 부분을 먼저 작성하는 것이 좋습니다.

``` cs
var data = GetData();

if( data == null )
{
    // 가져온 data를 처리하는 부분 (중략)
    return;
}

// ~~~
// 가져온 data를 처리하는 부분 (중략)
// ~~~
```

들여쓰기가 하나 줄어든 것은 덤입니다.

<br>

### 🔶 6-3. 간단해진 객체 초기화 방식을 사용합니다. [ 🚨 MUST ]

간단한 객체 초기화 방식을 사용하도록 합니다.

``` cs
// 사용하지 않는 컨벤션 1
var animal = new List<string>();
animal.Add("Rabbit");
animal.Add("Lion");
animal.Add("Dog");

// 사용하지 않는 컨벤션 2
var x = new SomeClass();
x.Property1 = value1;
x.Property2 = value2;

// 올바른 컨벤션 1
var animal = new List<string>
{
    "Rabbit",
    "Lion",
    "Dog"
}

// 올바른 컨벤션 2
var x = new SomeClass
{
    Property1 = value1,
    Property2 = value2,
};
```

<br>

### 🔶 6-4. 간단한 대리자 호출 방식을 사용합니다. [ 🚨 MUST ]

간단한 대리자 호출 방식을 사용하도록 합니다.

``` cs
// 사용하지 않는 컨벤션
if(SomeDelegate != null)
{
    SomeDelegate();
}

// 올바른 컨벤션
SomeDelegate?.Invoke();
```

<br>

### 🔶 6-5. `var` 키워드를 적절하게 사용합니다. [ ⚠ SHOULD ]

난잡하거나, 명백하거나, 중요하지 않은 유형 이름을 피하여 가독성을 높이는 경우, `var` 키워드를 사용합니다.

가독성을 높이는 예는 아래와 같습니다.

``` cs
// var를 사용하지 않을 경우
HumanoidController.BoneType.HandBoneType type 
        = GetBoneType<HumanoidController.BoneType.HandBoneType>();

// var를 사용할 경우
var type = GetBoneType<HumanoidController.BoneType.HandBoneType>();
```

다만, 무조건 사용을 권장하진 않습니다. 

다음과 같은 상황에서는 `var`를 사용합니다.

``` cs
// 유형이 분명한 경우
var apple = new Apple();
var request = Factory.Create<HttpRequest>();

// 다른 메소드에게"만" 직접 전달되는 임시 변수일 경우
var item = GetItem();
ProcessItem(item);
```

아래와 같은 상황에서는 `var` 를 사용하지 않는 것이 좋습니다.

``` cs
// 기본 유형을 저장할 경우
// var success = true; 보다 아래 코드 선호
bool success = true;

// 유형이 분명하지 않을 경우
// var number = 12 * GetData(); 보다 아래 코드 선호
double number = 12 * GetData();

// 사용자가 유형을 알아야 작업하기 좋은 경우 (오히려 var를 쓰지 않는게 가독성을 높이는 경우)
// var listOfItems = GetList(); 보다 아래 코드 선호
List<GameConsumableItem> listOfItems = GetList();
```

<br>

### 🔶 6-6. 함수 파라미터의 의미가 명확히 전달되도록 해야 합니다. [ ⚠ SHOULD ]

파라미터가 많은 함수의 경우, 가독성이 심히 낮아질 수 있습니다.

``` cs
// 사용하지 않는 컨벤션. 7과 false와 null이 의미하는 바는?
DecimalNumber product = CalculateProduct(values, 7, false, null);
```

다음과 같은 방식으로 해결합니다.

<ul>
<li> `bool` 형 파라미터나 type을 나타내는 파라미터는 enum을 사용하거나, <br> 함수 이름에 반영하는 것이 가독성이 향상될 수 있습니다.</li>
<li> 여러 구성 옵션이 있는 함수의 경우 모든 옵션을 보유하고 해당 인스턴스를 전달하는 <br> 단일 클래스 또는 구조체를 정의하는 것이 좋습니다. <ul>
    <li>옵션은 호출 사이트에서 이름으로 참조되므로 의미가 명확해집니다.</li>
    <li>함수 인수 수를 줄여 함수 호출을 더 쉽게 읽고 쓸 수 있습니다.</li>
    <li>다른 옵션이 추가될 때 호출 사이트를 변경할 필요가 없습니다.</li>
</ul></li>
<li> 호출 사이트에서 인수 의미를 명확히 하려면 <a href="https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments">명명된 인수를</a> 사용하는 것이 좋습니다 .</li>
</ul>

이를 적용하면, 다음과 같이 정리할 수 있습니다.

``` cs
ProductOptions options = new ProductOptions();
options.PrecisionDecimals = 7;
options.UseCache = CacheUsage.DontUseCache;
DecimalNumber product = CalculateProduct(values, options, completionDelegate: null);
```

<br>

### 🔶 6-7. **메서드 / 생성자 / 연산자가 한 줄일 경우, 식 본문을 사용합니**다. [ ⚠ SHOULD ]

메서드, 생성자, 연산자의 코드가 한 줄일 경우, 다음과 같이 작성합니다.

``` cs
class Customer
{
    private int age;

    // 메서드에 식 본문 사용
    public int GetAge() => this.age;

    // 생성자에 식 본문 사용
    public Customer(int age) => this.age = age; 
}
```

```cs
// 연산자에 식 본문 사용
public static ComplexNumber operator +(ComplexNumber c1, ComplexNumber c2) 
            => new ComplexNumber(c1.Real + c2.Real, c1.Imaginary + c2.Imaginary);
```

<br>

### 🔶 **6-8. 속성 / 접근자 / 람다식에 식 본문을 사용합니다**. [ ⚠ SHOULD ]

속성, 접근자, 람다식에 식 본문을 사용합니다.

``` cs
class Customer
{
    private int age;

    // 속성에 식 본문 사용
    public int Age => age;
}
```

``` cs
class Customer
{
    private int age;

    // 접근자에 식 본문 사용
    public int Age
    {
        get => age;
        set => age = value;
    }
}
```

``` cs
// 람다에 식 본문 사용
Func<int, string> f = a => a.ToString();
```