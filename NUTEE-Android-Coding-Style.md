## Android Coding Style

### 1. Kotlin Language Rules

[Kotlin 코드 스타일](https://kotlinlang.org/docs/reference/coding-conventions.html#coding-conventions-for-libraries)의 규칙을 따른다.

#### 	1.1 Import의 경우 전체를 다 표시할 것



### 2. Code/Comment Rule

package, import, class 또는 인터페이스 순으로 기술하고 각 블럭은 빈줄로 구분한다.

해당 class/interface 위에는 해당 클래스가 어떠한 기능을 하는지 간단 기술한다.

생명주기가 아닌 함수나 새로 구현한 함수 혹은 코드에 기능을 간단 기술한다.

단, 아주 단순하고 명시적인 부분은 기술하지 않는다.

위 모든 조건은 제3 작업자를 위해서 기술한다.

ex)

```kotlin
package kr.nutee.nutee_android

import android.content.Intent
import androidx.appcompat.app.AppCompatActivity
import android.os.Bundle
import android.os.Handler
import kr.nutee.nutee_android.main.MainActivity

/*
* Splash 화면 Activity
*/
class SplashActivity : AppCompatActivity() {

    private var mDelayHandler: Handler? = null
    private val SPLASH_DELAY: Long = 1000 //1 seconds

    private val mRunnable: Runnable = Runnable {
        // 아직 스레드가 끝나지 않은 경우
        if (!isFinishing) {
            val intent = Intent(applicationContext, MainActivity::class.java)
            startActivity(intent)
            finish() //종료
        }
    }

    //해당 Activity 생명주기 생성
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_splash)

        //핸들러 사용
        mDelayHandler = Handler()

        //딜레이 시간 후 실행되는 
        mDelayHandler!!.postDelayed(mRunnable, SPLASH_DELAY)

    }

    //생명주기가 끝났을 경우
    public override fun onDestroy() {
        //my DelayHandler is not null
        if (mDelayHandler != null) {
            //스레드 실행을 취소한다.
            mDelayHandler!!.removeCallbacks(mRunnable)
        }
        super.onDestroy()
    }
}

```

주석에 틀린 내용이나 잘못된 내용은 수정할 수 있다.



#### 	2.1 특별한 경우가 아닌이상 각 함수는 40줄 이상 작성하지 않는다.

​		함수가 40줄이 넘지 않도록 작성하며, 40줄을 넘긴경우 설계가 잘못된 것일 수 있음을 검토.



#### 	2.3 Define Fields in Standard Place

​		Fields 선언은 표준위치를 지킨다.



#### 	2.4 TODO, FIXME 주석문 이용

​		단기 처방 및 완벽하지 않은 해결책일 경우 해당 주석문을 사용하자.



### 3.로깅(Log)

로깅은 성능에 영항을 준다. 로깅하기 전에 먼저, 로그 레벨 이해 필수.

- **ERROR:** 항상 기록되는 레벨, 치명적 상황을 기록할때 사용하며 항상 기록되므로 조심스럽게 사용한다. 
- **WORNING**:  항상 기록되는 레벨, 심각한 상황을 기록, 사용자가 인식할 수 있는 오류 결과가 나타나고, 사용하던 데이터가 날아가고, 새로운 버전의 앱을 다운 받기 전에는 복구가 안될 경우 사용
- **INFORMATIVE**: 항상 기록되는 레벨, 오류는 아니지만 모두가 알아야하는 대단한 경우 기록한다.
- **DEBUG**: 디버그 모드에서만 기록되는 레벨, 디버깅 과정에서 관련 추가 정보를 기록할때 사용, 반드시 if문 안에 구현한다.혹시나, 다른 대안으로 리펙토링을 통해 logging 기능을 밖으로 빼는 방법을 생각해보기도 하는데 (re-factoring out), 이는 좋은 생각이 아니다. 왜냐하면, String 파라미터가 전달되면서 불필요한 String 생성이 발생하기 때문임.
- **VERBOSE**: 뭐든 로깅해도 되는 레벨 이지만, 디버깅 레벨 처럼 반드시 if구문내에 구현해야 함. 아니면 배포전에 아예 없애버리던가. 주로, 로깅보다는 그냥 필요 정보를 로깅할때 사용한다.



#### 사용

- (VERBOSE level 이 아닐경우) 하나의 모듈 내에 있는 하나의 function chain 내에서 오류는 가능한 한번만 보고 되어야 한다.
   method overloading 방식으로 methodA(param1) 가 methodA(param1, param2)를 호출하면 error는 methodA(param1, param2) 에서만 기록하자. 
- **반복되거나 동일한 작업이 예상되는 것은 일정한 조건을 걸어서 로깅**해라. 이를 테면, onTouchEvent 내에 로깅할때
- 네트웍 단절 상태등은 충분히 예상되는 내용이다. debug verbose 이상의 로깅을 하지 말것.
- 다른 앱에서 접근가능한 파일시스템 용량 초과 같은 이슈는 INFORMATIVE 이하 레벨로 검증 되지 않은 소스로부터 들어오는 잘못된 데이터 입력등의 이슈는 DEBUG 이하로 작성할 것.
- Log.v() 는 배포버전에서도 컴파일 된다. 레벨에 따라 로깅이 안될 뿐이지. 따라서 반드시 if 구문안에서 String을 처리해야함.
- 모든 로깅은 간결하고 누구나 쉽게 이해할 수 있어야 한다. 작성자만 알아볼 수 있게 하지 말 것. (DEBUG level 이상의 로깅의 경우)
- 가능한 한줄로 표현되게끔 해주세요. 너무 길지도 않게.
- 작업 성공 여부 같은 것은 VERBOSE 외에선 사용하지 말 것.
- 검사나 분석을 위한 임시 로깅은 반드시 DEBUG or VERBOSE level 에서만 작성할 것.
- 로깅으로 개인정보 등 보안 정보가 유출되지 않도록 각별히 신경 쓸것.
- println()등은 사용하지 말것. 가능하면 Log를 사용할 것.
- 로그가 로그를 만들게 하지 말자.



### 4.Activity 개발시

context를 별도 맴버로 선언하고 관리하지 않는다.







​		

