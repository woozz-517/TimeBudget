<h1 align="center">📅 TimeBudget — C# 기반 일정 자동 배치 알고리즘</h1>

<p align="center"><strong>가용시간과 마감일을 반영하는 일정 자동 배치</strong></p>

<p align="center"><img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt=".NET 8" src="https://img.shields.io/badge/.NET%208-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="WinForms" src="https://img.shields.io/badge/WinForms-186499?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-336884?style=flat&amp;logo=mysql&amp;logoColor=white"></p>

<p align="center">2026.08.10 – 08.21 · 5인 팀 · v1.1 · 자동 배치 계산과 저장</p>

<p align="center"><a href="https://github.com/woozz-517">프로젝트 목록</a> · <a href="#demo">시연</a> · <a href="#role">담당 업무</a> · <a href="#history">개발 이력</a> · <a href="#design">설계</a> · <a href="#checks">배치 예시</a> · <a href="#run">실행</a></p>

화요일까지 마쳐야 할 작업이 3시간인데 월요일과 화요일 저녁에 한 시간씩만 비어 있다면, 한 시간은 일정표에 넣을 수 없습니다. TimeBudget은 고정 일정과 마감일을 반영해 작업을 배치하고 **마감까지 끝내기 어려운 분량**을 미리 보여줍니다.

<a name="demo"></a>

## 🎬 시연

<p align="center">
  <a href="https://www.youtube.com/watch?v=cgF_cvMFdVg"><strong>▶ YouTube에서 전체 시연 보기 · 04:34</strong></a>
</p>

<table>
<tr>
<td width="50%" align="center"><a href="docs/images/auto-allocation.png"><img src="docs/images/auto-allocation.png" alt="자동 배치 결과" width="100%"></a></td>
<td width="50%" align="center"><a href="docs/images/home-calendar.png"><img src="docs/images/home-calendar.png" alt="월간 달력 및 상세 일정" width="100%"></a></td>
</tr>
<tr><td align="center">자동 배치 결과</td><td align="center">월간 달력 및 상세 일정</td></tr>
</table>

왼쪽은 8월 24일 기준 자동 배치 결과입니다. 날짜별로 배정된 작업과 마감일까지 배정하지 못한 30분을 확인할 수 있습니다.

오른쪽은 8월 20일 기준 월간 달력입니다. 날짜를 선택하면 해당 날짜에 배정된 작업과 고정 일정을 시간순으로 확인할 수 있습니다.

<a name="role"></a>

## 👨‍💻 담당 업무

- [자동 배치 계산기](TimeBudget/Service/ScheduleAllocationCalculator.cs)를 화면과 DB에서 분리했습니다. 이미 완료한 작업량을 제외하고, 시작한 일정은 유지하면서 남은 작업을 날짜별로 배치하도록 구현했습니다.
- [배치 서비스](TimeBudget/Service/ScheduleAllocationService.cs)에서 사용자가 미리보기로 확인한 일정을 저장하면 홈과 달력에 반영되도록 구현했습니다.
- [배정 저장소](TimeBudget/Repositories/DailyAllocationRepository.cs)에서 기존 일정을 교체하는 과정에 오류가 발생해도 이전 일정이 유지되도록 삭제와 추가를 하나의 트랜잭션으로 처리했습니다.

<a name="history"></a>

### 🔗 주요 기능과 PR

| 기능 | 변경 내용 | 팀 저장소 |
| --- | --- | --- |
| 자동 배치 | 마감일과 가용시간을 반영해 날짜별 작업량을 계산하고 연체 일정을 안내 | [PR #20](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/pull/20) |
| 미리보기와 저장 | 고정 일정이 바뀌면 저장을 중단하고, 저장에 성공하면 홈과 달력을 갱신 | [PR #26](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/pull/26) |

[woozz517](https://github.com/woozz517) 작성 커밋 · [배치 계산](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/commit/a13bb7a7f73befd466b812b196f0acbbf4b26b8e) · [저장 전 변경 확인](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/commit/a5f51bfd145f8f61f186661b0a997345bbc18815)

[병합된 PR 전체 보기](https://github.com/Esp3ra/2026-Moble-1st-Team-Project/pulls?q=is%3Apr+is%3Amerged+author%3Awoozz517)

<a name="design"></a>

## ⚙️ 설계와 문제 해결

### 미리보기를 확인하는 사이에 일정이 바뀌면

미리보기에서 비어 있던 시간에 새로운 약속이 생길 수 있습니다. [저장 직전](TimeBudget/Service/ScheduleAllocationService.cs#L278-L328)에 최신 일정으로 다시 계산해 사용자가 확인한 결과와 비교합니다. 고정 일정의 날짜나 시간이 바뀌었거나 배치 결과가 달라졌다면 저장을 중단하고 미리보기를 다시 계산하도록 안내합니다.

미리보기를 확인하는 동안 첫 작업의 시작 시각이 지났다면 [현재 시각을 기준으로 미리보기를 자동 갱신](TimeBudget/Forms/AutoAllocationControl.cs#L359-L394)합니다. 사용자는 변경된 시간대를 확인한 뒤 다시 저장할 수 있습니다.

### 빈 시간은 충분한데 마지막 작업이 들어가지 않는 경우

오전 9시부터 오후 2시까지 작업할 수 있는 날에 11시부터 30분간 고정 일정을 넣었습니다. 남은 시간은 4시간 30분으로, 90분짜리 작업 하나와 60분짜리 작업 세 개를 마치기에 딱 맞습니다.

긴 작업부터 배치할 때는 작업을 넣고 남는 시간이 가장 짧은 구간을 먼저 고릅니다. 이 방식대로 90분 작업을 오전 9시에 시작하면, 60분 작업 두 개를 배치한 뒤 두 구간에 30분씩 남습니다. 합치면 한 시간이지만 마지막 60분 작업을 한 번에 넣을 수 없습니다.

이럴 때는 [앞선 선택을 되돌려 다른 조합을 찾습니다](TimeBudget/Service/ScheduleAllocationCalculator.cs#L596-L635). 그래도 한 작업을 이어서 배치하기 어려울 때 [설정한 시간 단위로 작업을 나눕니다](TimeBudget/Service/ScheduleAllocationCalculator.cs#L536-L563).

![하루 목표량을 늘리며 연속 배치와 분할 배치를 시도하는 과정 및 90분 작업을 옮긴 전후 시간표](docs/images/allocation-search.png)

<a name="checks"></a>

## 🧪 v1.1 계산기로 확인한 배치 예시

계산기는 **90분 작업을 11시 30분에 배치**했습니다. 이렇게 하면 네 작업을 각각 한 구간에 배치할 수 있습니다.

| 빈 구간 | 첫 선택을 유지한 경우 | 계산기가 찾은 배치 |
| --- | --- | --- |
| 09:00–11:00 | 90분 작업 후 30분 남음 | 60분 + 60분 |
| 11:30–14:00 | 60분 작업 두 개 후 30분 남음 | 90분 + 60분 |

<details>
<summary>마감까지 시간이 부족한 경우</summary>

월요일과 화요일에 각각 19시부터 20시까지 시간을 비워 두고, 화요일까지 마쳐야 하는 180분 작업을 입력했습니다. 각 조건은 기본 설정에 하나씩 적용했습니다.

| 입력 조건 | 새로 배정한 시간 | 미배정 시간 |
| --- | ---: | ---: |
| 기본 조건 | 120분 | 60분 |
| 월요일 19시부터 고정 일정 30분 추가 | 90분 | 90분 |
| 월요일을 배치 대상에서 제외 | 60분 | 120분 |
| 작업 중 60분을 이미 완료 | 120분 | 0분 |

두 예시 모두 화면과 DB를 연결하지 않고 계산기만 실행해 확인했습니다.

</details>

### 🗂️ 코드 구성

| 경로 | 기술과 용도 |
| --- | --- |
| [Forms](TimeBudget/Forms/) · [Ui](TimeBudget/Ui/) | C# WinForms 입력 화면, 미리보기와 달력 |
| [Service](TimeBudget/Service/) | 가용시간 계산, 일정 배치와 저장 전 검증 |
| [Repositories](TimeBudget/Repositories/) · [SQL](SQL/) | MySQL 8 조회·저장과 스키마 구성 |

<a name="run"></a>

## 🚀 실행 방법

**실행 환경** · Windows, .NET 8 SDK, MySQL 8.0

Visual Studio 2022를 사용한다면 **.NET 데스크톱 개발** 워크로드를 설치합니다.

### 1. 데이터베이스 준비

처음 설치할 때는 MySQL에서 아래 두 스크립트만 순서대로 실행합니다.

```text
SQL/01_create_database.sql   # timebudget_db 생성
SQL/02_create_tables.sql     # 테이블과 기본 데이터 생성
```

스크립트는 앱의 기본 사용자를 만들지만 MySQL 접속 계정은 만들지 않습니다. `timebudget_db`에 조회·추가·수정·삭제 권한이 있는 MySQL 계정을 준비합니다.

`03`~`05`는 이전 버전 DB를 쓰던 경우에만 실행하는 마이그레이션 스크립트입니다.

### 2. 연결 문자열 설정

1. 파일 탐색기에서 `%LOCALAPPDATA%`를 열고 `TimeBudget` 폴더가 없으면 만듭니다.
2. [예제 설정 파일](TimeBudget/dbsettings.example.json)을 `%LOCALAPPDATA%\TimeBudget\dbsettings.json`으로 복사합니다.
3. 복사한 파일의 `User ID`와 `Password`에 MySQL 계정명과 비밀번호를 입력합니다. 서버 주소나 포트가 다르면 `Server`와 `Port`도 수정합니다.

환경 변수를 설정했다면 사용자 설정 파일보다 우선합니다. `TIMEBUDGET_DB_CONNECTION_STRING`에 지정한 연결 문자열을 먼저 확인하고, 값이 없으면 `TIMEBUDGET_DBSETTINGS_PATH`에 지정한 JSON 파일을 읽습니다.

### 3. 실행

Visual Studio 2022에서 `TimeBudget.sln`을 열어 실행하거나 저장소 루트에서 아래 명령을 실행합니다.

```powershell
dotnet run --project .\TimeBudget\TimeBudget.csproj
```

> 연결 설정이 없거나 예제 비밀번호 `CHANGE_ME`를 그대로 두면 ‘데이터베이스 설정 확인’ 안내가 표시됩니다. 화면은 열리지만 일정 조회, 자동 배치, 저장은 사용할 수 없습니다.
