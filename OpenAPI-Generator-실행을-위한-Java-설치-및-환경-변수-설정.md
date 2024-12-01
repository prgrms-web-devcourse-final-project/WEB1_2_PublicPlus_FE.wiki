# Java 설치 및 환경 변수 설정 가이드

## Windows 환경
### 1. Java JDK 설치

1. [Java 다운로드 페이지](https://www.oracle.com/java/technologies/downloads/)에 접속합니다.
2. **Windows x64 Installer** (예: Java SE Development Kit 17) 다운로드를 선택합니다.
3. 다운로드 받은 설치 파일을 실행합니다.
4. 기본 설정으로 "다음" 버튼을 클릭하여 설치를 진행합니다.

### 2. 환경 변수 설정

**2.1. JAVA_HOME 변수 설정**

1. **Windows 키 + R**을 누르고, "sysdm.cpl"을 입력하여 시스템 속성 창을 엽니다.
2. **고급** 탭으로 이동한 후, **환경 변수** 버튼을 클릭합니다.
3. **시스템 변수** 섹션에서 **새로 만들기** 버튼을 클릭합니다.
4. **변수 이름**에 `JAVA_HOME`을 입력하고, **변수 값**에 Java가 설치된 경로를 입력합니다. (예: `C:\Program Files\Java\jdk-17`)
5. **확인** 버튼을 클릭합니다.

**2.2. Path 변수 설정**

1. **시스템 변수** 목록에서 `Path` 변수를 찾아 선택한 후, **편집** 버튼을 클릭합니다.
2. **환경 변수 편집** 창에서 **새로 만들기** 버튼을 클릭하여 새로운 줄을 추가합니다.
3. 새로운 줄에 `%JAVA_HOME%\bin`을 입력합니다.
4. **확인** 버튼을 클릭하여 창을 닫습니다.

### 3. 설치 확인

1. 명령 프롬프트(cmd)를 열고, 다음 명령어를 입력합니다:

   ```bash
   java -version

2. Java 버전 정보가 표시되면, 설치가 성공적으로 완료된 것입니다.

***

## macOS 환경
### 1. Java JDK 설치

1. [Java 다운로드 페이지](https://www.oracle.com/java/technologies/downloads/)에 접속합니다.
2. **macOS Installer** (예: Java SE Development Kit 17) 다운로드를 선택합니다.
3. 다운로드 받은 .dmg 파일을 실행합니다.
4. 화면의 안내에 따라 설치를 진행합니다.

### 2. 환경 변수 설정
1. 터미널을 엽니다.
2. 사용하는 셸에 따라 프로필 파일을 엽니다:
```bash
# zsh 사용 시
vim ~/.zshrc

# bash 사용 시
vim ~/.bash_profile
```

3. 파일에 다음 내용을 추가합니다:
```bash
export JAVA_HOME=$(/usr/libexec/java_home)
export PATH=$JAVA_HOME/bin:$PATH
```

4. 변경사항을 적용합니다:
```bash
# zsh 사용 시
source ~/.zshrc

# bash 사용 시
source ~/.bash_profile
```

### 3. 설치 확인

1. 터미널에서 다음 명령어를 실행합니다:
```bash
java -version
echo $JAVA_HOME
```

2. Java 버전 정보가 표시되면, 설치가 성공적으로 완료된 것입니다.

***

**이제 OpenAPI Generator를 실행할 준비가 되었습니다.**