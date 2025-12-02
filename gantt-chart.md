```mermaid
gantt
    title 운동 앱 개발 프로젝트 (V1)
    %% 날짜 형식을 YYYY-MM-DD로 지정
    dateFormat YYYY-MM-DD
    %% X축에 월-일 만 표시
    axisFormat %m-%d
    
    %% 1. 프로젝트 설정 (ID: p1)
    section 1. 프로젝트 설정
    프로젝트 생성 및 버전 설정 (1.0) :p1_task1, 2025-10-14, 1d

    %% 2. 핵심 기능 V1 (p1_task1이 끝나고 시작)
    section 2. 핵심 기능 (V1)
    만보기 V1 (하드웨어 센서) (2.1)   :p2_task1, after p1_task1, 7d
    운동 체크리스트 (2.2)         :p2_task2, after p2_task1, 7d
    타이머 V1 (스톱워치) (2.3)      :p2_task3, after p2_task2, 7d

    %% 3. 기능 고도화 (타이머 V1(p2_task3)이 끝나고 시작)
    section 3. 기능 고도화
    타이머 V2 (알림/카운트다운) (3.0) :p3_task1, after p2_task3, 7d

    %% 4. 탭 및 캘린더 (p3_task1이 끝나고 시작)
    section 4. 탭 및 캘린더
    하단 탭 및 캘린더 UI (4.1) :p4_task1, after p3_task1, 2d
    캘린더-체크리스트 연동 (4.2) :p4_task2, after p4_task1, 2d

    %% 5. 데이터 영구화 (p4_task2가 끝나고 시작)
    section 5. 데이터 영구화
    데이터 저장 (SharedPreferences) (5.0) :p5_task1, after p4_task2, 1d
    자정 초기화 로직 (5.1)         :p5_task2, after p4_task2, 1d

    %% 6. 커뮤니티 및 챌린지
    section 6. 사용자 커뮤니티 및 챌린지
    로그인 ui (6.0):p6_task1, after p5_task1, 2d
    로그인 데이터(6.1):p6_task2, after p5_task1, 3d
    커뮤니티 기능(6.2):p6_task3, after p6_task2,3d
    챌린지 기능(6.3):p6_task4, after p6_task3,3d

    %% 7. 커뮤니티 및 챌린지
    커뮤니티 기능_2(7.1):p7_task1, after p6_task4,,3d
    챌린지 기능_2(7.2):p7_task2, after p6_task4,3d
