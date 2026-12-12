# andMusicServer

간단한 **Spring Boot(2.2.x) 기반 서버 템플릿/연습 프로젝트**입니다.

현재 저장소는 최소 구성(애플리케이션 엔트리포인트 + 테스트)만 포함하고 있어, 실제 API/DB 연동/배포 설정 등은 추가 구현이 필요합니다.

## Tech
- Java 8 (`sourceCompatibility = 1.8`)
- Spring Boot `2.2.5.RELEASE`
- Gradle

## Project Structure
- `src/main/java/com/android/music/MusicAndApplication.java` — Spring Boot 엔트리포인트
- `src/main/resources/application.properties` — 설정 파일(현재 비어있음)
- `src/test/...` — 기본 테스트

## Run
```bash
# macOS/Linux
./gradlew bootRun

# Windows
gradlew.bat bootRun
```

기본 포트는 Spring Boot 기본값(대개 8080)이며, 변경하려면 `application.properties`에 `server.port=...`를 추가하세요.

## Notes
- 이 레포는 과거 실험/연습 성격으로 보이며, 기능이 거의 없어서 README는 “현재 상태를 정확히 설명”하는 방향으로 최소 작성했습니다.
