# Implude_assignment
---
## 소개
1.  이름 : endHorseLinking
2.  알고리즘 : 프로그램 내에 있는 리스트에 단어를 나열해서 끝말잇기를 실행
3.  특징 :  dartpad에 맞춰진 프로그램
4.  목적 :  기초적인 dart문법을 사용한 dartpad 전용 프로그램 제작
---
## **프로그램 내용 소개**
### **typedef** **활용**
+ typedef WordChecker = **bool** Function(String current, String next);
+ WordChecker checker = (String current, String next) {
    return current[current.length - 1] == next[0];
  }; 에서 return을 0, 또는 1로 하기 위해 boolian을 활용
---
### **enums** **활용**
+ enum GameState {
  playing,
  success,
  fail,
}
> if (**state == GameState.success**) {
        print("모든 단어를 사용했습니다!");
        print("게임 성공!");
        break;
      }
      if (**state == GameState.fail**) {
        print("더 이상 이어갈 단어가 없습니다.");
        print("총 성공 횟수 : $successCount");
        break;
      }
>> 성공, 실패, 진행의 유무를 간편하게 구분
---
### **abstract class** **활용**
+ abstract class GameStart {
  void start()};
> **class Background ***extends*** GameStart**
>> Background에 GameStart에 들어있는 start()함수를 포함
---
## **코드 흐름 정리**
---
> game.start(); 시작 함수 실행
>> void start() {
    currentWord ??= words.first.text;
    usedWords.add(currentWord!);
    print("시작 단어 : $currentWord");
    print("-------------------");
    while (true) {
      GameState state = nextTurn(); .... 현재 단어와 게임 종료의 유무를 판단
>>> GameState nextTurn() {
    List<String> nextWords = findNextWords();
    if (nextWords.isEmpty) {
      return GameState.fail;
    }
    String next = nextWords.first;
    usedWords.add(next);
    currentWord = next;
    successCount++; .... 할 수 있는 남은 단어가 끝나면 게임 종료 아니면 다음 단어를 받고 진행
>>>>   List<String> findNextWords() {
    return [
      for (var word in words)
        if (!usedWords.contains(word.text) &&
            checker(currentWord!, word.text))
          word.text
    ];
  } for문을 활용해서 **words** 에서 할 수 있는 남은 단어를 확인
>>>>>  WordChecker checker = (String current, String next) {
    return current[current.length - 1] == next[0];
  }; **current** 의 마지막 인덱스와 **next** 의 마지막 인덱스를 비교
---
## **❌주의사항❌**
이 프로그램은 **dartpad** 에 맞춰진 프로그램이므로 외부에서 입력을 받는것이 불가능하다.
즉, 리스트에 단어를 이미 입력해서 끝말잇기를 하는것이 아니라 **외부에서 입력을 받아 실제 게임하는 형식**은 만드는 것이 불가능하다.
