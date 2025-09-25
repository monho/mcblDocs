# 기본 설정

프로젝트의 기본 설정 방법을 안내합니다.

## 설정 파일

### config.json

메인 설정 파일입니다:

```json
{
  "app": {
    "name": "My Application",
    "version": "1.0.0",
    "port": 3000
  },
  "database": {
    "host": "localhost",
    "port": 5432,
    "name": "myapp_db"
  },
  "logging": {
    "level": "info",
    "file": "logs/app.log"
  }
}
```

### 환경 변수

다음 환경 변수들을 설정할 수 있습니다:

| 변수명 | 설명 | 기본값 |
|--------|------|--------|
| `NODE_ENV` | 실행 환경 | `development` |
| `PORT` | 서버 포트 | `3000` |
| `DB_HOST` | 데이터베이스 호스트 | `localhost` |
| `LOG_LEVEL` | 로그 레벨 | `info` |

## 고급 설정

### 커스텀 미들웨어

```javascript
// middleware/custom.js
module.exports = (req, res, next) => {
  // 커스텀 로직
  next();
};
```

### 플러그인 설정

```javascript
// plugins/config.js
module.exports = {
  plugins: [
    'plugin-name',
    {
      name: 'another-plugin',
      options: {
        key: 'value'
      }
    }
  ]
};
```

## 설정 검증

설정이 올바른지 확인하려면:

```bash
npm run config:validate
```