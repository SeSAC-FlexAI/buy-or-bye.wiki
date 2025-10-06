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
  2. 결과 화면이 흥미로워야함 -> MBTI별 캐릭터를 만들어서 해결함

- 10/6 현재 마이페이지에 로그인 기능이 있지만 이제 회원가입시 MBTI와 재무 상태 진단을 연결하려면 어차피 페이지를 바꿔야 하고
  대시보드나 가계부도 회원가입이 되어있지 않으면 쓸모없기 때문에 loginPage와 registerPage를 따로 생성하는게 필요
  이제 마이페이지에서는 로그아웃 버튼만 보여주면 됨. 앱의 진입점은 loginPage로 하고 이미 로그인이 되어있으면 대시보드로 이동

- 로그인 전역 상태 관리
  App.jsx에:
  ```
  import { useAuth } from "../contexts/AuthContext";

  function App() {
  return (
    // AuthProvider가 최상단에서 BrowserRouter를 감싸서 모든 라우팅 컴포넌트에 Auth Context를 제공
    <AuthProvider>
      <BrowserRouter>
      ...
    </AuthProvider>
  ```
- 이렇게 하면 페이지 어디서든 `const { isLoggedIn } = useAuth();`로 로그인이 되어있는지 체크할 수 있음
- 지금 가져올 수 있는 값들은 { token, user, isLoggedIn, login, logout } 이 다섯가지.
- 다만 현재 코드에서는 isLoggedIn은 현재 액세스 토큰이 존재하는지 여부만 알 수 있기 때문에 토큰의 유효기간이 끝났는지 어떤지는 확인할 수 없음
- 로그인은 되어있는데 만료된 액세스 토큰을 헤더에 넣어서 요청을 보내는 순간 401 에러가 날 수 있음
- 개발 시간이 없으니 가장 간단한 해결책은 세션 만료 페이지를 하나 만들고 401에러를 catch해서 강제 로그아웃 후에 세션 만료 페이지로 이동시키는 것임.
- 세션 만료 페이지에는 간단한 안내 문구와 로그인 화면으로 버튼만 있으면 충분할듯