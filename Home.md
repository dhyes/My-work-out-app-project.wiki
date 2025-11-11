gantt
    title 운동 앱 개발 프로젝트 (V1)
    dateFormat YYYY-MM-DD
    axisFormat %m-%d
    
    %% 1. 프로젝트 설정
    section 1. 프로젝트 설정
    프로젝트 생성 (1.0) : 2025-11-10, 1d

    %% 2. 핵심 기능 V1
    section 2. 핵심 기능 (V1)
    만보기 V1 (2.1)     : after 1-1, 1d
    체크리스트 (2.2)    : after 1-1, 1d
    타이머 V1 (2.3)      : after 1-1, 1d

    %% 3. 기능 고도화
    section 3. 기능 고도화
    타이머 V2 (알림/카운트다운) (3.0) : after 2-3, 2d

    %% 4. 탭 및 캘린더
    section 4. 탭 및 캘린더
    하단 탭 및 캘린더 UI (4.1) : after 3-1, 2d
    캘린더-체크리스트 연동 (4.2) : after 4-1, 1d

    %% 5. 데이터 영구화
    section 5. 데이터 영구화
    데이터 저장 (SharedPreferences) (5.0) : after 4-2, 1d
    자정 초기화 로직 (5.1)         : after 5-1, 1d

    %% 6. 기능 수정
    section 6. 기능 수정
    만보기 V2 (가속도 테스트) (6.0) : after 5-2, 1d