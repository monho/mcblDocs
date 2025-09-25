# 설치 가이드

이 페이지에서는 프로젝트를 설치하고 설정하는 방법을 안내합니다.

## 시스템 요구사항

- Node.js 14.0 이상
- npm 또는 yarn 패키지 매니저
- Git

## 설치 단계

### 1. 저장소 클론

```bash
git clone https://github.com/your-username/your-project.git
cd your-project
```

### 2. 의존성 설치

```bash
npm install
# 또는
yarn install
```

### 3. 환경 설정

프로젝트 루트에 `.env` 파일을 생성하고 필요한 환경 변수를 설정합니다:

```env
NODE_ENV=development
PORT=3000
```

### 4. 프로젝트 실행

```bash
npm start
# 또는
yarn start
```

## 문제 해결

설치 중 문제가 발생하면 [문제 해결](../reference/troubleshooting.md) 페이지를 참조하세요.