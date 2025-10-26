# 🎨 PicoArt - Vercel 배포 가이드

## 📦 프로젝트 구조

```
picoart-vercel/
├── index.html          # 프론트엔드 (메인 페이지)
├── api/
│   ├── convert.js      # 변환 시작 API
│   └── status.js       # 상태 확인 API
├── vercel.json         # Vercel 설정
└── README.md           # 이 파일
```

## 🚀 배포 방법

### 방법 1: Vercel CLI (추천)

1. **Vercel CLI 설치** (선택사항)
```bash
npm install -g vercel
```

2. **로그인**
```bash
vercel login
```

3. **배포**
```bash
cd picoart-vercel
vercel
```

### 방법 2: Vercel 웹사이트 (더 쉬움!)

1. https://vercel.com 로그인

2. **"Add New"** → **"Project"** 클릭

3. **"Import Git Repository"** 섹션에서:
   - GitHub 저장소 연결
   - 또는 **"Deploy from a template"** → **"Browse All Templates"**

4. **또는 직접 업로드:**
   - 이 폴더를 ZIP으로 압축
   - Vercel 대시보드에서 드래그 & 드롭

5. **배포 완료!**
   - 자동으로 URL 생성됨 (예: picoart-abc123.vercel.app)

## 🔧 로컬 테스트 (선택사항)

```bash
cd picoart-vercel
vercel dev
```

브라우저에서 http://localhost:3000 접속

## ✅ 작동 원리

### CORS 문제 해결

```
❌ 이전 (실패):
브라우저 → Replicate API (CORS 차단!)

✅ 지금 (성공):
브라우저 → Vercel 서버 → Replicate API
```

### 서버리스 함수

- `/api/convert.js` - 스타일 변환 시작
- `/api/status.js` - 변환 상태 확인

서버에서 실행되므로 CORS 문제 없음!

## 💰 비용

- **Vercel:** 무료 (Hobby Plan)
  - 월 100GB 대역폭
  - 무제한 배포
  - 자동 HTTPS

- **Replicate:** 사용량 기반
  - $5 무료 크레딧
  - $0.0059/회 변환

## 🎯 사용 방법

1. 배포된 URL 접속
2. Replicate API 토큰 입력
3. 사진 업로드 + 스타일 선택
4. 변환 시작!

## 📝 환경 변수 (선택사항)

더 안전하게 하려면 Vercel 대시보드에서 환경 변수 설정:

```
REPLICATE_API_TOKEN=r8_xxxxxxxxxxxxx
```

그러면 프론트엔드에서 토큰 입력 불필요!

## 🐛 문제 해결

### 배포 후 404 에러
- vercel.json 파일이 있는지 확인
- routes 설정 확인

### API 호출 실패
- Vercel Functions 로그 확인
- API 토큰 유효성 확인

### 느린 변환 속도
- Replicate API는 10-20초 소요 (정상)
- Cold start 시 더 느릴 수 있음

## 📞 지원

- Vercel 문서: https://vercel.com/docs
- Replicate 문서: https://replicate.com/docs

---

**🎉 배포 성공하면 URL 공유해서 모두가 사용할 수 있어요!**
