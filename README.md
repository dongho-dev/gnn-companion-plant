# gnn-companion-plant

## Problem Description

동반 식재(Companion plating)란 서로 다른 식물을 가까이 심으면, 서로에게 유익한 식물들을 말한다. 이유는 해충, 꽃가루받이, 유익한 곤충서식 등의 이유가 있다. 동반 식재는 인류의 문명역사만큼 오래되었으며, 인류 발전에 큰 기여를 하였다. 

파일 companion_plants.csv 는 wikipedia의 동반 식재 식물들의 목록정보이다. 
 - src : 식물명
 - Link : 관계 타입 (help, helped_by, avoid)
 - dst : 식물명
 - label: src가 속하는 class (vegetables, herbs, flowers, fruits)

### 요구사항1.
test dataset size를 20%로 두고, src 의 class를 예측하는 프로그램을 작성하고, 최대한 정확도를 높이시오.

### 요구사항2.
test 파일을 입력으로 받아서 학습한대로 src의 class를 출력하시오.

### 요구사항 3.
5분내외 프로젝트 발표준비


### 제출물
10/13 수업전에 출력해서 제출

다음 순서로 깔끔하고 보기 쉽게 출력하여서 제출하시오.

1. 정확도 출력 화면
2. loss function 그래프 화면
3. test 파일 출력 화면
4. 소스코드 전체
5. 본인 프로젝트 특징/배운점/의견/느낀점/불만/제안 등
