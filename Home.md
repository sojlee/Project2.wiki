# Welcome to the Project2 wiki!
## 함수 소개 
  - **filestat1 ()** <br>
text1의 파일 정보를 가져오는 함수이다. stat 구조체 포인터 중 하나인 stat1에 저장된다.<br>
stat함수에 인자로 text1과 stat1을 넣어, text1의 파일정보를 가져와 stat1에 저장한다.<br>
  - **filestat2 ()**<br>
text2의 파일 정보를 가져오는 함수이다. stat 구조체 포인터 중 하나인 stat2에 저장된다.<br>
stat함수에 인자로 text2과 stat2을 넣어, text2의 파일정보를 가져와 stat2에 저장한다.<br>
  - **filetime1 ()** <br>
text1의 시간 정보를 가져오는 함수로, struct tm* 형식의 time1에 저장된다.
그 후에 int형 전역변수인 time1_tm_mon, time1_tm_mday, time1_tm_hour, time1_tm_min에 
time1의 멤버변수인 tm_mon, tm_mday, tm_hour, tm_min을 저장한다. 
  - **filetime2 ()** <br>
text2의 시간 정보를 가져오는 함수로, struct tm* 형식의 time2에 저장된다.
  - **sizecmp ()**<br>
text1, text2의 크기를 비교하는 함수이다. stat structure의 off_t st_size를 사용하여 크기 정보를 가져온다.<br>
text1의 크기가 크다면 text1 is bigger를 출력한다.<br>
text2의 크기가 크다면 text2 is bigger를 출력한다.<br>
둘의 크기가 같다면 sizes are equal을 출력한다.<br> 
  - **blockcmp ()**
text1, text2의 블럭의 크기를 비교하는 함수이다. stat structure의 blkcnt_t st_blocks를 사용하여 블럭 크기 정보를 가져온다.<br>
text1의 크기가 크다면 text1 is bigger를 출력한다.<br>
text2의 크기가 크다면 text2 is bigger를 출력한다.<br>
둘의 크기가 같다면 sizes are equal을 출력한다.<br>
  - **datecmp ()** <br>
text1과 text2의 시간을 월, 일 단위로 비교하는 함수이다. <br>
우선 date compare 문구를 출력한다. <br>
월 단위로 time1_tm_mon과 time2->tm_mon을 비교한다.
그 둘이 같으면 일 단위로 넘어가 time1_tm_mday와 time2->tm_mday를 비교한다.
일 단위 비교도 했을 때 같을 경우, same date가 출력된다.
월/일 단위 비교를 했을 때 같지 않을 경우 text1, text2 둘 중 그 값(월 or 일)이 적은 파일의 이름에 is early를 붙여서 출력된다. <br> (ex. text1 is early) 
  - **timecmp ()** <br>
text1과 text2의 시간을 시, 분 단위로 비교하는 함수이다. <br>
우선 time compare 문구를 출력한다. <br>
시 단위로 time1_tm_hour과 time2->tm_hour을 비교한다.
그 둘이 같으면 분 단위로 넘어가 time1_tm_min와 time2->tm_min를 비교한다.
분 단위 비교도 했을 때 같을 경우, same time이 출력된다.
시/분 단위 비교를 했을 때 같지 않을 경우 text1, text2 둘 중 그 값(시 or 분)이 적은 파일의 이름에 is early를 붙여서 출력된다. <br>(ex. text1 is early)
***
## 실행 방법
콘솔창 환경에서 프로젝트 폴더 경로에 **gcc -o test main.c**를 입력해서 컴파일하여 **./test**를 입력해 실행한다.
***
## 결과 안내
콘솔창에 **./test**를 입력한 후에 **ls -l**을 입력해 text1과 text2의 size, 시간 정보를 비교하면서 확인한다.

밑은 그 예이다. <br>
pgm@PGM-notebook:~/soften2/Project2$ ./test <br>
size compare <br>
text2 is bigger.

block compare <br>
text2 is bigger.

date compare <br>
same date

time compare <br>
text1 is early

pgm@PGM-notebook:~/soften2/Project2$ ls -l <br>
total 28 <br>
-rw-rw-rw- 1 pgm pgm   106 May 21 18:58 README.md <br>
-rwxrwxrwx 1 pgm pgm  3138 May 22 18:00 main.c <br>
-rwxrwxrwx 1 pgm pgm 17392 May 22 18:01 test <br>
-rw-rw-rw- 1 pgm pgm    83 May 21 17:32 text1 <br>
-rw-rw-rw- 1 pgm pgm  1504 May 21 17:48 text2 <br>

ls -l의 결과 text2의 파일 크기가 text1의 파일 크기보다 크다.<br>
또한, text1과 text2의 date는 같으나, time은 text1이 14분 가량 일찍 수정되었다.<br>

따라서 main.c를 수행한 결과와 일치한다. 