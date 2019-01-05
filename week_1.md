코딩멘토링 1주차 학습 내용




- 파이썬 설치 및 IDE(통합 개발환경) 파이참 설치

- Git 설치 / Github 가입 및 설정

   Github는 Git의 플랫폼 환경이며 무료/유료 버전이 있다

   무료 버전 : 자유로운 무제한 공개 저장소 (오픈소스)

   유료 버전 : 무제한 개인 저장소 (비공개)

-파이썬의 특징, 변수, 자료형, if문, for문




# 파이썬특징

- 파이썬 확장자 .py

- 파이썬은 다른 언어와 같이 중괄호 {}를 이용하여 코드 블록을 구분하지 않고 들여쓰기 탭을 이용하여 구분

   >>들여쓰기를 하지 않으면 프로그램이 실행되지 않는다

   >>조건문 등의 다양한 문법을 사용할 때 동일선상의 시행 구문을 알릴 수 있다

- if문, for문 등은 맨 끝에 : (세미콜론)을 통해서 구분해줘야한다

- 파이썬은 자동으로 자료형을 결정해준다

   파이썬 : a =1

   C언어, 자바 등 : int a = 1

- 파이썬 주석은 #을 사용하고 사용하는 이유는 나를 포함해 다른 프로그래머들이 소스코드의 흐름을 쉽게 파악

   할 수 있도록 하기 위함이다




# 변수

-변수(Variable) : 변할 수 있는 값

-변수명은 가능하면 명시적으로 해주는게 좋다 (이해하는 편리함)

-변수명에 예약어는 사용할 수 없다

 ex) 'True', 'and', 'False' 등

-A=B는 A와 B가 같다가 아닌 'B의 값을 A에 담는다'라는 뜻이다

  같다라는 의미는 ==로 표시해야 한다

-변수명을 만들때 카멜케이스와 파스칼케이스로 두가지 형태가 있다(시각적인 편리함_협업)
 기본 : updateeventfrompage

 카멜케이스 : updateEventFromPage

 파스칼케이스 : update_event_from_page





# 연산자

-증감연산자는 기존에 사용하던 형태를 보다 짧게 줄여준다는 특징이 있다

  흔히 사용되는 a= a+1은 a += 1로 축약될 수 있다

-관계 연산자

  A == B : A와 B가 같은지 판별

  A != B : A가 B와 다른지 판별

  A > B : A가 B보다 큰지 판별

  A < B : A가 B보다 작은지 판별

-논리 연산자는 여러 개의 수식을 논리적으로 연산하는 역할을 수행한다

  A and B : A와 B가 모두 참인지 판별

  A or B : A 혹은 B가 참인지 판별

  not A : A가 거짓인지 판별




# List

- 비슷한 성질을 가진 객체의 나열

- 대괄호 []를 사용해서 타입을 지정한다

- 리스트에 시작번호은 1이 아닌 0부터 시작한다. 

- 리스트는 수정과 삭제가 용이하다

a = [1,2,3,4,5]

print(a[0])

a[0]은 리스트 a의 첫번째 요소값을 말한다

결과값은 당연히 1이 출력된다



aFruitList = ['banana', 'apple', 'orange']
aFruitList[0] = 'banana'
print(aFruitList[0])
print(aFruitList[1])
print(aFruitList[2])

aFruitList[0]은 첫번째 요소값을 뜻하므로 'banana'가 출력되고 나머진 차례대로 'apple', 'orange'가 출력된다

banana

apple

orange





# Tuple

- 리스트는 []으로 둘러싸지만 튜플은 ()로 둘러싼다

- 리스트는 그 값의 생성, 삭제, 수정이 가능하지만 튜플은 한 번 설정된 값을 변경할 수 없다
t1=()
t2=(1,)
t3=(1,2,3)
t4=1,2,3

t2처럼 단지 1개의 요소만을 가질 때에는 요소 뒤에 콤마(, )를 반드시 붙여야 한다

t4처럼 괄호()를 생략해도 무방하다는 점이 있다

프로그래밍 할때에는 튜플과 리스트를 구분해서 사용하는 것이 유리하다 (변경 유무)

평균적으로 튜플보다는 리스트를 더 많이 사용하게 된다










# 함수

- printf() : 사용자에게 특정한 값을 문자열 형태로 출력하는 함수

   printf('Hello') > Hello




- input() : 사용자로부터 입력을 받아 문자열 형태로 반환하는 함수

   변수 = input()




- int() : 문자열, 실수 등의 자료형을 정수형으로 바꿀 수 있는 함수




- range() : 숫자 범위를 표현할  때 이용하는 함수

   0부터 10 미만의 숫자를 포함한다 (끝 숫자는 포함하지 않는다)

   range(1, 7) > 1,2,....6




- len() : 객체의 길이를 나타내는 함수







#  if 조건문

 조건에 따라서 프로그램의 실행 방향을 결정

if 첫번째 조건문
    수행할 문장
elif 나머지 조건문
    수행할 문장
else 
    수행할 문장

들여쓰기가 중요한데 동일한 블록 내의 코드는 동일한 공백을 유지해야 한다

elif는 이전 조건문이 거짓일 때 수행되고 개수에 제한 없이 사용할 수 있다

else는 if문이 거짓일 때 실행된다





# for 반복문

 조건에 부합하는 한 특정한 명렁어를 반복하기 위해 사용한다for 변수 in 리스트, 문자열, 튜플
    수행할 문장


# 연습하기




## var

a = 1 
b = 2  
print (a+b)

결과값은 3이 나온다




## if문 1
money=6000
if money < 2000:
    print("버스 타라")
elif money > 5000:
    print("택시 타라")
else:
    print("걸어가라")

money가 6000원이므로 5천원보다 많은 조건문이 충족이 된다 

결과값은 택시 타라










## if문 2  (입력에 따른 결과값 출력)

aFruitList = ["사과", "바나나"]
Fruitname = input("어떤 과일을 사고 싶으세요?")
print("{0}를 설명해드릴게요" .format(Fruitname))
if Fruitname == aFruitList[0]:
    print("사과는 3000원입니다")
elif Fruitname == aFruitList[1]:
    print("바나나는 1000원입니다")
else:
    print("그 과일은 안팝니다")

ex)       사과                                        딸기

사과를 설명해드릴게요             딸기를 설명해드릴게요

사과는 3000원입니다                  그 과일은 안팝니다










## for문 1



aFruitList = ['banana', 'apple', 'orange']

for sFriutName in aFruitList:
    print(sFriutName)





banana

apple

orange




## for문 2

result = 0
for i in range(1, 10):
    result = result + i
    print(result)


range의 첫번째 요소부터 마지막 요소까지 차례로 변수 i에 대입된 후 

result값이 변수 i씩 증가할때 print(result)를 수행한다

결과값은 1 3 6 10 15 21 28 36 45 

여기서 print(result)의 들여쓰기를 안한다면 결과값은 45가 된다







## for문과 if문 1








result = 0
for i in range(1, 10):
    result = result + i
    if result % 2 == 0:
        print(result)




위와 같은 예제에서 짝수만 나올 조건을 만들자면 이렇게 된다

결과값은 6 10 28 36




## for문과 if문 2






marks = [90, 25, 67, 45, 80]
number = 0
for mark in marks:
    number = number + 1
    if mark < 60:
        continue
    print("%d번 학생 축하합니다 합격입니다." % number)





점수가 60 이하이므로 60점 이하인 학생인 경우에는 참이 되어 다음 수행할 문장인 continue문을 수행하게 된다

따라서 축하 메시지를 출력하는 부분인 print문을 수행하지 않고 for문의 처음으로 다시 돌아가게 되어 60점 이하인 학생들이면 print문은 수행되지 않을 것이다

>>여기서 60점 이하인 학생들은 참이 되므로 continue문을 수행해서 다시 돌아가기 때문에 출력이 안되는 건 알겠지만

그 반대인 1,3,5번 학생들이 왜 출력되는지는 이해가 안간다




## for문과 if문 3 (위와 같은 예제로 range 함수를 이용한 방법)

marks = [90, 25, 67, 45, 80]
for number in range(len(marks)):
    if marks[number] < 60:
        continue
    print("%d번 학생 축하합니다. 합격입니다." % (number+1))


1번 학생 축하합니다. 합격입니다. 

 3번 학생 축하합니다. 합격입니다.

 5번 학생 축하합니다. 합격입니다.

range(len(marks)) = 5
