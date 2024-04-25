![title](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/a10f1b21-669d-4a58-acd6-3c23dc644b2f)

# How To Use FNS Client Team Lint Wizard

본 문서는 `Convention Wizard For Unity`를 사용하는 방법에 대해 설명합니다.

---

## 🔶 1. 어떤 기능이 있나요?

`Convention Wizard For Unity`에는 크게 4가지 기능이 있습니다.

- Visual studio Extension 관리
- Unity Code base 관리
- C# 프로젝트 코드 컨벤션 설정 파일 관리
- C#용 코드 스니펫 관리

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/4787fce7-5cad-4acb-901c-ef75817f5bc0)

현재는 **Windows VS 2019, VS2022**만 지원한다는 점을 명심하세요!

<br><br>

---

## 🔶 2. 다른 페이지

* [📚 Convention Wizard For Unity 코드 컨벤션](https://github.com/KimYC1223/ConventionWizardForUnity/wiki/Convention-Wizard-For-Unity-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98)
* 🕹 Custom Code Convention을 적용하는 방법

<br><br>

---

## 🔶 3. 기초 사용법

`Convention Wizard For Unity`를 실행하면, 자동으로 최신버전이 있는지 확인하게 됩니다.

| 최신버전일 경우 | 최신버전이 아닐경우 |
|:---------------:|:-------------------:|
| ![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/d525d722-418c-43bc-af61-865212203e66) | ![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/2845c09c-1651-4098-8ce9-0b1043f7e5d2) |

만약 최신 버전이 아니라면 업데이트를 하는 것을 권장 드립니다.

최신 버전으로 맞추시면 `예(Y)`를 눌러 [Github Release 페이지](https://github.com/KimYC1223/ConventionWizardForUnity/releases/)로 이동한 뒤, 설치하시면 됩니다.

<br><br>

---

## 🔶 4. Visual Studio Extension 관리하는 법

`FNS Client Team Lint Wizard`는 다음 3가지 VS 확장을 사용하고 있습니다.

- **CodeMaid** : `CodeMaid.config`파일을 통해 파일 저장시 코드를 깔끔하게 다듬어줍니다.
- **SonarLint** : `.editorconfig` 파일을 통해 정적 분석을 진행합니다.
- **Guidelines** : 에디터에서 130글자를 쉽게 확인할 수 있는 선을 그어줍니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/f0b213fd-08fe-4d42-ba71-bb627e754752)

사용을 위해서, 원하는 Visual Studio 버전에 맞는 Extension을 설치하면 됩니다.

큰 이슈가 없다면, 모두 설치를 진행하시면 됩니다.

해당 기능을 제거하고 싶다면, `확장` > `확장 관리 (M)` > `설치됨` 을 눌러 제거하시면 됩니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/68bb28ec-7790-4e22-88cf-e02016853234)

> 해당 기능은 **Visual Studio를 설치하고** 최초 1회만 적용하면 됩니다.

<br><br>

---

## 🔶 5. Unity Code base 관리하는 법

Unity에서 새로운 script를 만들면, 아예 빈 파일이 아닌 특정 템플릿을 가진 파일이 생성됩니다.

이를 Unity codebase라고 하는데, 이 Unity Codebase를 자주 사용하는 템플릿으로 변경하는 기능입니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/2d25fe12-d5c9-4c36-ad4d-3afd89ca5d7d)

`찾기` 버튼을 눌러, Unity Editor가 설치된 경로를 지정하고, `코드베이스 변경`을 누르면 됩니다.

기본값은 **`C:\Program Files\Unity`** 입니다.

만약 특수한 경로에 설치했다면 해당 경로를 지정하면 됩니다. 

<br>

해당 기능은 프로젝트에 관계 없이 PC 자체의 Unity code base를 변경하는 것이기 때문에,

이를 변경하고 싶다면 `원복하기` 버튼을 눌러 기존 code base를 사용하도록 복구할 수 있습니다.

> 💡 **Unity 에디터를 새로 설치하거나 Wizard를 업데이트 할 때 마다,**  적용하면 됩니다.

<br><br>

---

## 🔶 6. Unity 코드 컨벤션 설정 파일 관리하는 법

`Convention Wizard For Unity`에서, 정적 분석을 위해 다음 2가지 파일을 참고합니다.

* `.editorconfig`
* `CodeMaid.config`

이 두 파일은 미리 정의된 여러가지 컨벤션을 정의해놓은 설정 파일로서, IDE에서 이 파일을 바탕으로 정적 분석을 진행하게 됩니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/ec29bd87-3351-433d-bfd0-3e14af7f2a4b)

`찾기`를 눌러 컨벤션을 적용할 프로젝트를 찾습니다. 

Unity 프로젝트를 기준으로, **sln 파일이 있는 위치를 설정하면 됩니다.**

그 후, `Unity 프로젝트에 코드 컨벤션 적용` 버튼을 눌러 컨벤션 설정파일을 갱신하면 됩니다.

적용 후, IDE가 켜져있다면 종료 후 다시 실행해 주세요.

> 💡 **Unity 프로젝트를 새로 만들거나 Wizard를 업데이트 할 때 마다,** 적용하면 됩니다.

<br>

### 🔷 6-1. 근데, 정적 분석은 어떻게 하나요?

6번 항목을 다 진행한 후, IDE의 좌측 하단의 Error와 Warning 표시를 클릭합니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/1a253110-9008-4ef4-b409-51a529ef8be4)

또는 보기 > 오류 목록 (I) 를 클릭합니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/83fc234a-2d21-4d3d-92f7-5b5b3b9bab58)

그럼 아래처럼 오류가 뜨는 것을 볼 수 있습니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/2b5022e6-eeef-413a-b444-3224d9143478)

가장 이상적인 가이드는, Commit & Push전에 해당 오류와 경고를 모두 없애는 것입니다.

메세지 항목은 강제가 아닌 컨벤션 항목들입니다. 

<br><br>

---

## 🔶 7. C# 코드 스니펫 관리하는 법

`Convention Wizard For Unity`에서, 기본으로 지원하는 코드 스니펫은 다음 6가지입니다.

- `CW_class.snippet`
- `CW_fields.snippet`
- `CW_private_method.snippet`
- `CW_private_static_method.snippet`
- `CW_public_method.snippet`
- `CW_public_static_method.snippet`

> ❓ [근데, 코드 스니펫이 뭔가요?](https://ko.wikipedia.org/wiki/%EC%8A%A4%EB%8B%88%ED%8E%AB)

<br>

### 🔷 7-1. 근데 코드 스니펫은 어떻게 쓰나요?

일단, 스니펫 파일을 가져와야합니다. 다음 2가지 경우가 있습니다.

- `FNS Client Team Lint Wizard`를 통해 처음 스니펫을 적용하는 경우

    - **7-1-1** 항목으로 이동하세요

- `FNS Client Team Lint Wizard`를 통해 처음 스니펫을 적용한 경험이 있는 경우

    - **7-1-2** 항목으로 이동하세요

<br>

#### 💠 7-1-1. 처음 스니펫을 적용하는 경우

일단, 스니펫 파일을 저장할 폴더를 만들어 줍니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/0a0a89eb-3c9e-4c15-9e0b-dca43550632c)

본 가이드에서는 `C:\Snippets\CS` 로 하겠습니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/b9897ba4-9703-4d70-a80e-b0edca4e6bf1)

`찾기`를 눌러 만들어준 폴더를 가르킵니다. 그 후, `C# 코드 스니펫 다운로드 및 업데이트` 버튼을 눌러줍니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/ab0e3069-354b-4da8-b8fa-972ec9331475)

새로운 스니펫들이 생성되었습니다. **7-1-3** 항목으로 이동하세요.

<br>

#### 💠 7-1-2. 예전에 한 번 스니펫을 적용한 경험이 있는 경우

예전에 지정했던 스니펫 파일이 저장된 위치를 찾습니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/37132086-95f0-44df-ac23-c60673bdebd3)

본 가이드에서는 `C:\Snippets\CS` 로 하겠습니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/c5907a03-547e-488f-96cc-aebc671ed7e1)

`찾기`를 눌러 만들어준 폴더를 가르킵니다. 그 후, `C# 코드 스니펫 다운로드 및 업데이트` 버튼을 눌러줍니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/10a0623c-036d-4ab4-b25f-f1ffcf4804bd)

스니펫들이 업데이트 되었습니다.  **7-1-3** 항목으로 이동하세요.

<br>

#### 💠 7-1-3. IDE에 적용하기

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/50a9943d-c55a-4774-a3fe-4a52597998f5)

Visual Studio를 실행하고, `도구` > `코드 조각 관리자 (T)...` 를 선택합니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/d503e282-65be-4815-afa4-64b25a48f031)

그 후, 언어를 `CSharp`로 맞춰준 후, `추가(A)...` 를 눌러, **7-1-1** 또는 **7-1-2** 항목에서 지정했던 폴더를 선택합니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/ca677a6f-0c10-4dca-80a3-87ca0bf49ef4)

그럼 이제 IDE에서 스니펫을 사용할 수 있게 되었습니다.

사용하기 전, **IDE를 한번 종료 후 다시 실행해 주세요**

<br>

#### 💠 7-1-4. IDE에서 사용하기

IDE에서, C# 파일을 수정할때, `#cw` 라고 입력합니다. *(CW : Convention Wizard)*

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/333ec86d-083c-4346-971c-6e222345549a)

그럼 자동완성으로 추가한 코드 스니펫이 생긴것을 볼 수 있습니다.

`Tab`키를 눌러 원하는 스니펫을 코드 본문에 추가합니다.

![image](https://github.com/KimYC1223/ConventionWizardForUnity/assets/40852277/fc30b047-2654-4386-bfff-67d29a564c77)

추가 된 후, 하이라이트 된 부분을 수정해 사용하면 됩니다.

하이라이트 포커스를 다음으로 넘길 때에도 마찬가지로 `Tab` 키를 눌러 이동하면 됩니다.

<br>

---

## 🔶 8. 문의 사항 및 건의 사항

피드백은 언제나 환영입니다. 

추가 질문사항은 다음 메일로 말씀해주세요!

* [kau_esc@naver.com](mailto:kau_esc@naver.com)
* [kimyc1223@gmail.com](mailto:kimyc1223@gmail.com)
* [kim.youngchan@kakao.com](mailto:kim.youngchan@kakao.com)

감사합니다.



