# Truth Table to BDD

진리표를 읽어 축약된 이진 결정 다이어그램(BDD)을 만들고 그림으로 출력하는 C 프로그램입니다.

![BDD 출력 예시](graph.png)

## 실행

그림을 만들려면 [Graphviz](https://graphviz.org/)의 `dot` 명령이 필요합니다.

```
gcc -o bdd bdd.c
./bdd
```

4비트 덧셈기의 `s3_table.txt`(합의 최상위 비트)와 `carry_table.txt`(자리올림)를 읽어, 두 함수가 노드를 공유하는 BDD를 `bdd.dot`과 `graph.png`로 저장합니다. 다른 진리표를 쓰려면 `main()`의 파일 이름을 바꿉니다.

## 입력 형식

첫 줄은 변수 이름, 나머지 줄은 0과 1이며 마지막 열이 출력입니다.

```
A B Out
0 0 0
0 1 0
1 0 0
1 1 1
```

## 동작 방식

1. 진리표로 결정 트리를 만듭니다.
2. ITE(If-Then-Else) 연산으로 중복 노드와 불필요한 노드를 제거합니다.
3. 결과를 DOT 파일로 쓰고 PNG로 변환합니다.

변수 순서는 입력 파일의 열 순서로 고정되며, 순서 최적화는 구현하지 않았습니다.

`build_bdd_from_truth_table`은 @BBOK, @54isash의 코드를 참고했습니다.
