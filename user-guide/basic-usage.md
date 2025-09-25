# 기본 사용법

이 페이지에서는 프로젝트의 기본적인 사용 방법을 설명합니다.

## 시작하기

### 기본 명령어

가장 자주 사용되는 명령어들입니다:

```bash
# 프로젝트 시작
npm start

# 개발 모드로 실행
npm run dev

# 테스트 실행
npm test

# 빌드
npm run build
```

### 기본 API 사용

```javascript
// 기본 사용 예제
const MyApp = require('my-app');

const app = new MyApp({
  port: 3000,
  debug: true
});

app.start();
```

## 주요 기능

### 1. 데이터 처리

```javascript
// 데이터 생성
const data = app.createData({
  name: 'example',
  type: 'test'
});

// 데이터 조회
const result = app.getData('example');

// 데이터 업데이트
app.updateData('example', { status: 'active' });
```

### 2. 이벤트 처리

```javascript
// 이벤트 리스너 등록
app.on('data:created', (data) => {
  console.log('새 데이터가 생성되었습니다:', data);
});

// 이벤트 발생
app.emit('custom:event', { message: 'Hello' });
```

### 3. 미들웨어 사용

```javascript
// 미들웨어 등록
app.use((req, res, next) => {
  console.log('요청 처리 중...');
  next();
});

// 라우트별 미들웨어
app.get('/api/users', authMiddleware, (req, res) => {
  res.json({ users: [] });
});
```

## 설정 옵션

### 기본 설정

```javascript
const config = {
  // 서버 설정
  server: {
    port: 3000,
    host: 'localhost'
  },
  
  // 데이터베이스 설정
  database: {
    url: 'mongodb://localhost:27017/myapp'
  },
  
  // 로깅 설정
  logging: {
    level: 'info',
    format: 'json'
  }
};
```

## 다음 단계

- [고급 기능](advanced-features.md)에서 더 복잡한 사용법을 확인하세요
- [팁과 트릭](tips-and-tricks.md)에서 유용한 팁들을 살펴보세요