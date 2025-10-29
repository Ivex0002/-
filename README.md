# 🎓 클래스 문법 쉽게 이해하기

## 1. 클래스가 뭔가요?

**클래스 = 객체를 만드는 설계도 (붕어빵 틀)**

```typescript
// 붕어빵 틀 (클래스)
class 붕어빵 {
  속재료: string

  constructor(속: string) {
    this.속재료 = 속
  }

  먹기() {
    console.log(`${this.속재료} 붕어빵 맛있다!`)
  }
}

// 붕어빵 찍어내기 (인스턴스 생성)
const 팥붕 = new 붕어빵('팥')
const 슈붕 = new 붕어빵('슈크림')

팥붕.먹기()  // "팥 붕어빵 맛있다!"
슈붕.먹기()  // "슈크림 붕어빵 맛있다!"
```

---

## 2. 우리 코드의 클래스들

### 🔹 TokenManager 클래스

```typescript
export class TokenManager {
  // 📦 속성 (데이터 보관함)
  private accessToken: string | null = null

  // 🏗️ 생성자 (초기화)
  // new TokenManager() 할 때 자동 실행
  // (지금은 비어있음)

  // 🔧 메서드 (기능/동작)
  getAccessToken() {
    return this.accessToken  // 토큰 꺼내기
  }

  setAccessToken(token: string) {
    this.accessToken = token  // 토큰 저장하기
  }

  clearTokens() {
    this.accessToken = null  // 토큰 지우기
  }
}

// 사용 예시
const tokenManager = new TokenManager()  // 인스턴스 생성
tokenManager.setAccessToken('abc123')    // 메서드 호출
console.log(tokenManager.getAccessToken())  // 'abc123'
```

**왜 클래스를 썼나?**

- ✅ 토큰 관련 기능을 한 곳에 모음
- ✅ 데이터(accessToken)와 기능(get/set)을 함께 관리
- ✅ 여러 곳에서 같은 인스턴스 공유 가능

---

### 🔹 HttpClient 클래스

```typescript
export class HttpClient {
  // 📦 속성들
  private client: AxiosInstance           // axios 클라이언트
  private tokenStorage: TokenStorage      // 토큰 매니저
  private refreshPromise: Promise | null  // 토큰 갱신 Promise

  // 🏗️ 생성자 (설정 받아서 초기화)
  constructor(config: HttpClientConfig) {
    this.tokenStorage = config.tokenStorage

    // axios 클라이언트 생성
    this.client = axios.create({
      baseURL: config.baseURL,
      timeout: config.timeout || 30000
    })

    // 인터셉터 설정
    this.setupInterceptors()
  }

  // 🔧 메서드들
  private setupInterceptors() {
    // 요청/응답 가로채기 설정
  }

  public async request(url, method, config) {
    // HTTP 요청 실행
  }
}

// 사용 예시
const httpClient = new HttpClient({
  baseURL: 'http://localhost:3000/api',
  tokenStorage: tokenManager
})

const data = await httpClient.request('/users', 'GET')
```

**왜 클래스를 썼나?**

- ✅ HTTP 요청 관련 복잡한 로직 캡슐화
- ✅ 토큰 자동 삽입, 갱신 등 기능을 내부에서 처리
- ✅ 설정(config)을 한 번만 하고 재사용

---

### 🔹 WebSocketClient 클래스

```typescript
export class WebSocketClient {
  // 📦 속성들
  private ws: WebSocket | null = null
  private url: string
  private tokenStorage: TokenStorage
  private reconnectAttempts: number = 0

  // 🏗️ 생성자
  constructor(config: WebSocketClientConfig) {
    this.url = config.url
    this.tokenStorage = config.tokenStorage
    this.config = config
  }

  // 🔧 메서드들
  public async connect() {
    // WebSocket 연결
  }

  public send(data) {
    // 메시지 전송
  }

  public close() {
    // 연결 종료
  }
}

// 사용 예시
const wsClient = new WebSocketClient({
  url: 'ws://localhost:3000/ws',
  tokenStorage: tokenManager
})

await wsClient.connect()
wsClient.send('Hello!')
```

**왜 클래스를 썼나?**

- ✅ WebSocket 연결 상태 관리
- ✅ 자동 재연결 로직
- ✅ 토큰 갱신 처리

---

## 3. 클래스의 핵심 개념

### 🔑 1) private vs public

```typescript
class 은행계좌 {
  private 잔액 = 10000      // 외부에서 직접 접근 불가
  public 계좌번호 = '123'   // 외부에서 접근 가능

  public 조회() {
    return this.잔액  // 메서드를 통해서만 접근
  }

  public 입금(금액: number) {
    this.잔액 += 금액
  }
}

const 내계좌 = new 은행계좌()
console.log(내계좌.계좌번호)  // ✅ OK
console.log(내계좌.잔액)       // ❌ 에러! private
console.log(내계좌.조회())     // ✅ OK (10000)
```

**왜 private를 쓰나?**

- ✅ 데이터 보호 (외부에서 함부로 수정 못함)
- ✅ 내부 구현 숨기기
- ✅ 안전한 인터페이스 제공

---

### 🔑 2) constructor (생성자)

```typescript
class 자동차 {
  private 연료량: number

  // 생성자: new 자동차() 할 때 실행
  constructor(초기연료: number) {
    this.연료량 = 초기연료
    console.log('자동차 생성!')
  }

  주유(리터: number) {
    this.연료량 += 리터
  }
}

// 생성 시 초기값 전달
const 내차 = new 자동차(50)  // "자동차 생성!" 출력
내차.주유(20)
```

**왜 필요한가?**

- ✅ 객체 생성 시 초기 설정
- ✅ 필수 데이터 받기
- ✅ 초기화 로직 실행

---

### 🔑 3) this (나 자신)

```typescript
class 사람 {
  이름: string

  constructor(이름: string) {
    this.이름 = 이름  // this = 지금 만들어지는 객체
  }

  인사() {
    console.log(`안녕, 나는 ${this.이름}이야`)
    //                    ↑ 내 이름
  }
}

const 철수 = new 사람('철수')
const 영희 = new 사람('영희')

철수.인사()  // "안녕, 나는 철수이야"
영희.인사()  // "안녕, 나는 영희이야"
```

**this = 현재 인스턴스 자기 자신**

---

## 4. 왜 클래스를 쓰나요?

### ❌ 클래스 없이 (함수만 사용)

```typescript
// 토큰을 전역 변수로 관리
let accessToken: string | null = null

function getAccessToken() {
  return accessToken
}

function setAccessToken(token: string) {
  accessToken = token
}

// 문제:
// - 여러 곳에서 같은 변수 공유 (위험)
// - 관련 기능이 흩어짐
// - 재사용 어려움
```

### ✅ 클래스 사용

```typescript
class TokenManager {
  private accessToken: string | null = null

  getAccessToken() {
    return this.accessToken
  }

  setAccessToken(token: string) {
    this.accessToken = token
  }
}

// 장점:
// - 데이터와 기능이 함께 있음
// - 여러 인스턴스 생성 가능
// - 캡슐화 (private)
```

---

## 5. 실전 예시: HttpClient 사용 흐름

```typescript
// 1. 인스턴스 생성 (한 번만)
const httpClient = new HttpClient({
  baseURL: 'http://localhost:3000/api',
  tokenStorage: tokenManager
})
// ↓ constructor 실행
// ↓ axios 클라이언트 생성
// ↓ 인터셉터 설정

// 2. 요청 보내기 (여러 번)
const users = await httpClient.request('/users', 'GET')
// ↓ 자동으로 토큰 삽입
// ↓ 401 시 자동 갱신
// ↓ 에러 처리

const newUser = await httpClient.request('/users', 'POST', {
  data: { name: 'John' }
})
// ↓ 같은 httpClient 재사용
// ↓ 같은 설정, 같은 토큰 스토리지
```

---

## 6. 클래스 vs 함수 비교

|          | 클래스       | 함수          |
| -------- | --------- | ----------- |
| 데이터 보관   | ✅ 인스턴스 속성 | ❌ 매번 인자로 전달 |
| 상태 유지    | ✅ 쉬움      | ⚠️ 클로저 필요   |
| 관련 기능 묶기 | ✅ 자연스러움   | ⚠️ 여러 함수 분산 |
| 재사용      | ✅ 여러 인스턴스 | ✅ 함수 호출     |
| 캡슐화      | ✅ private | ❌ 없음        |

---

## 7. 핵심 정리

```typescript
// 클래스 = 설계도
class 클래스이름 {
  // 속성 = 데이터 보관
  private 내부용데이터: string
  public 외부용데이터: number

  // 생성자 = 초기화
  constructor(설정: Config) {
    this.내부용데이터 = 설정.값
  }

  // 메서드 = 기능/동작
  public 외부에서호출() {
    this.내부에서만호출()
  }

  private 내부에서만호출() {
    // 로직
  }
}

// 사용 = 인스턴스 생성
const 인스턴스 = new 클래스이름({ 값: 'test' })
인스턴스.외부에서호출()
```

---

## 8. 우리 프로젝트에서 클래스를 쓴 이유

### TokenManager

- ✅ 토큰을 **안전하게** 보관 (private)
- ✅ get/set/clear 기능을 **한 곳에** 모음

### HttpClient

- ✅ 복잡한 HTTP 로직 **캡슐화**
- ✅ 설정을 **한 번만** 하고 재사용
- ✅ 토큰 자동 삽입/갱신 **내부에서 처리**

### WebSocketClient

- ✅ 연결 상태를 **내부에서** 관리
- ✅ 재연결, 토큰 갱신 **자동 처리**

---

## 💡 비유로 이해하기

```
클래스 = 스마트폰 설계도

- 속성 (데이터): 배터리, 메모리, 화면
- 생성자: 공장에서 조립
- 메서드 (기능): 전화걸기(), 문자보내기(), 사진찍기()
- private: 내부 회로 (사용자 접근 불가)
- public: 버튼, 화면 (사용자 사용 가능)

const 내폰 = new 스마트폰({ 배터리: '5000mAh' })
내폰.전화걸기('010-1234-5678')
```

---

## 🎯 마무리

**클래스 = 관련된 데이터와 기능을 하나로 묶은 설계도**

```typescript
// 간단한 예시
class 계산기 {
  private 결과 = 0

  더하기(숫자: number) {
    this.결과 += 숫자
    return this
  }

  빼기(숫자: number) {
    this.결과 -= 숫자
    return this
  }

  결과값() {
    return this.결과
  }
}

const 계산 = new 계산기()
const 답 = 계산.더하기(10).빼기(3).결과값()  // 7
```

**핵심 키워드:**

- `class` - 설계도 정의
- `new` - 인스턴스 생성
- `constructor` - 초기화
- `this` - 나 자신
- `private` - 외부 접근 불가
- `public` - 외부 접근 가능

