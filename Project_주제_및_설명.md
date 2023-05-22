<br/>

<p align="center"><img src="https://user-images.githubusercontent.com/127232362/236803763-d7a4a44d-aa7b-4365-a893-741131e109d7.jpg" height="300px" width="300px"></p>

# 💸 MoneyFolio App 주제
 - 돈의 수입과 지출을 관리하는 가계부 프로그램 

<br/>

# 🖥️ MoneyFolio App 에 대한 소개
  - 수입과 지출을 기록하고 관리함으로써 사용되는 돈의 흐름을 파악할 수 있습니다.
  - 일별, 월별 수입과 지출을 각각 확인할 수 있습니다.
  - 고정적인 수입과 지출은 별도로 관리하지 않아도 설정을 통해 자동으로 처리해줍니다.
  - 용도에 대한 분류를 통해 수입과 지출을 세부적으로 관리할 수 있습니다.

<br/>

# 👩🏻‍🤝‍🧑🏼 함수 담당자
 ### 정지민
```c
void searchCateEx(Moneyfolio *mf[], int total);               // 지출 분류별 검색 기능
void searchCateIn(Moneyfolio *mf[], int total);               // 수입 분류별 검색 기능
void searchIncome(Moneyfolio *mf[], int total);               // 수입내역 검색 기능
void searchExpense(Moneyfolio *mf[], int ctotal);              // 지출내역 검색 기능

void dayList(Moneyfolio *mf[], int total);                 // 일일 내역 list 기능
void monthList(Moneyfolio *mf[], int total);               // 월별 내역 list 기능
void sumList(Moneyfolio *mf[], int total);                 // 일별 내역 list + 합계 출력 기능

int main(void);
void save(Moneyfolio *mf[], int total);                     // 일별 내역 list +  합계 저장기능
int selectIE();                                 // 수입, 지출 고르는 기능
int selectMenu();                               // 메뉴 고르는 기능
```

<br/>

### 정광진
```c
int addIncome(Moneyfolio *mf);                  // 수입내역 추가
int addExpense(Moneyfolio *mf);                 // 지출내역 추가
int addfIncome(Moneyfolio *mf[], int count);    // 고정수입내역 추가
int addfExpense(Moneyfolio *mf[], int count);   // 고정지출내역 추가

void updateIncome(Moneyfolio *mf);              // 수입내역 수정
void updateExpense(Moneyfolio *mf);             // 지출내역 수정

int deleteIE(Moneyfolio *mf);                   // 내역 삭제

int selectNo(Moneyfolio *mf[], int count);      // 선택하고자 하는 내역의 index
void getDate(Moneyfolio *mf);                   // Date 입력받는 수
int compare_date(const void* first, const void* second);        // 날짜 순서로 sorting하는 compare()
```

