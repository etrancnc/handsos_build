# handsos_build

핸즈SOS적립프로그램 자동 업데이트 배포 repo입니다.

이 repo에는 소스코드를 올리지 않습니다.

- `latest.json`: 프로그램이 최신 버전을 확인하는 파일
- GitHub Releases: `handsos_update.zip` 배포 파일 보관

Windows 배포 빌드가 완료되면 Release에 `handsos_update.zip`을 올리고,
main 브랜치의 `latest.json`을 최신 빌드 정보로 갱신합니다.
