```mermaid
---
config:
  theme: neutral
  look: classic
---
flowchart TD
    start1(["진입점 1(게스트)"])
    start2(["진입점 2(회원가입)"])
    start3(["진입점 3(회원)"])
    stop1(["이탈"])
    subgraph QuizPage["/quiz"]
        state1{{"
            const [answers, setAnswers] = useState([]);
        "}}
        quiz[/"소비 성향 MBTI 검사"/]
    end
    subgraph ResultPage["/result"]
        sharedResult["공유된 소비 성향 MBTI 결과 확인"]
        result["소비 성향 MBTI 결과 확인"]
        condition1{"
            결과를 저장해두고
            내게 맞는 유용한 정보를
            지속적으로 얻고 싶은가?"}
        condition2{"결과가 흥미로웠나?"}
        share["공유하기"]
    end
    subgraph LoginPage["/login"]
        loginState{{"
            const { isLoggedIn } = useAuth();
        "}}
        condition3{"로그인 되어 있는가?"}
        login["로그인"]
    end
    subgraph RegisterPage["/register"]
        registerInput[/"회원가입 정보 입력"/]
        condition4{"소비 성향 MBTI 결과가 있는가?"}
        register["회원가입"]
    end
    subgraph AnalysisPage["/analysis"]
        analysisState{{"
            const [formData, setFormData] = useState(initialFinancialData);
        "}}
        analysis[/"재무 상태 진단"/]
    end
    subgraph DashboardPage["/dashboard"]
    end
    start1 --> sharedResult --> state1 --> quiz --> result --> condition1
    condition1 -- "N" --> condition2
    condition1 -- "Y" -----> start2
    condition2 -- "N" --> stop1
    condition2 -- "Y" --> share
    share --> start1
    loginState --> condition3
    condition3 -- N --> login
    condition3 -- Y --> DashboardPage
    start2 --> registerInput
    registerInput --> condition4
    condition4 -- N --> state1
    condition4 -- Y --> analysisState --> analysis --> register
    register ---> start3
    start3 --> loginState
    login --> DashboardPage
```

- 공유-게스트 유입의 선순환을 위해서는 2가지가 중요
  1. 결과를 저장해둘 수 있으며 내게 맞는 유용한 정보를 지속적으로 얻을 수 있음을 MBTI 결과 화면에서 어필
  2. 결과 화면이 흥미로워야함 -> MBTI별 캐릭터를 생성함으로써 해결함