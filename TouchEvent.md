- AIR 기본 터치, 클릭 이벤트를 관리하기 위해 프레임워크에서 생성한 클래스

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