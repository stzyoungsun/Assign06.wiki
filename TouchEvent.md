1) TouchEvent 클래스 - AIR 기본 터치, 클릭 이벤트를 관리하기 위해 프레임워크에서 생성한 클래스
``` .actionscript
/**
 * flash.events.TouchEvent를 상속받은 클래스. 터치 정보를 가진 Touch 객체를 인자로 가진다.
 */
public class TouchEvent extends flash.events.TouchEvent
{
	private var _touch:Touch;
		
	public static const TOUCH:String = "touch";
	public static const TRIGGERED:String = "triggered";
		
	public function TouchEvent(touch:Touch, type:String, bubbles:Boolean = false)
	{
		super(type, bubbles);
		_touch = touch;
	}
		
	public function get touch():Touch { return _touch; }
}

* 프레임워크에서 발생하는 모든 터치이벤트는 TOUCH:String 를 사용한다.
* TRIGGERED:String은 버튼을 터치했을 때, 발생하는 이벤트 타입이다.
```

2) Touch 클래스 - 터치된 위치 정보를 가진 클래스. 현재 터치의 위치, 이전 터치의 위치 정보를 갖고 있다.
``` .actionscript
public class Touch
{
	// 터치의 상태
	private var _phase:String;
		
	// 터치의 현재 위치
	private var _globalX:Number;
	private var _globalY:Number;
		
	// 터치의 이전 위치
	private var _previousGlobalX:Number;
	private var _previousGlobalY:Number;
		
	public function Touch()
	{
		_phase = TouchPhase.HOVER;
	}
		
	public function get phase():String { return _phase; }
	public function set phase(value:String):void { _phase = value; }

	public function get globalX():Number { return _globalX; }
	public function set globalX(value:Number):void
	{
		// phase가 MOVED일 때만 _previousGlobalX와 globalX의 값이 차이나도록 설정
		// MOVED 이외의 상태일 때는 _globalX와 _previousGlobalX의 값이 동일
		previousGlobalX = (phase == TouchPhase.MOVED) ? _globalX : value;
		_globalX = value; 
	}
		
	public function get globalY():Number { return _globalY; }
	public function set globalY(value:Number):void
	{
		// set globalX와 같은 원리
		previousGlobalY = (phase == TouchPhase.MOVED) ? _globalY : value;
		_globalY = value;
	}
		
	public function get previousGlobalX():Number { return _previousGlobalX; }
	public function set previousGlobalX(value:Number):void { _previousGlobalX = value; }
		
	public function get previousGlobalY():Number { return _previousGlobalY; }
	public function set previousGlobalY(value:Number):void { _previousGlobalY = value; }
}
```

3) TouchPhase 클래스 - 터치의 현재 상태를 정의하는 클래스
``` .actionscript
public final class TouchPhase
{
	public function TouchPhase() { throw new Error("Abstract Class"); }
		
	// PC에서 마우스의 HOVER 상태
	public static const HOVER:String = "hover";
	// 터치가 시작되었을 때의 상태
	public static const BEGAN:String = "began";
	// 터치하면서 이동할 때의 상태
	public static const MOVED:String = "moved";
	// 터치가 종료될 때의 상태
	public static const ENDED:String = "ended";
}
```