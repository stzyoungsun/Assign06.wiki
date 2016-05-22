1) 메테오

* 적, 보스 뿐만아니라 장애물의 등장으로 게임의 재미를 더했습니다.
* 메테오는 플레이어 위치 추적 -> 경고창 발생 -> 메테오 투척
* 위의 3가지의 시퀀스로 동작합니다.

***

2) 메테오 영상  
![1] (http://i.imgur.com/CSllAzl.gif)

***

3) render()

``` .actionscript
/** 
 * 메테오 발사 명령에 후 순서에 따라 메테오를 발사합니다. 케릭터 추적 -> 경고 -> 발사
 */		
public override function render():void
{
	super.render();
			
	if(GameSetting.instance.pause) { return; }
			
	if(_shootFlag == true)
	{
		var curTimer:int = getTimer();
						
		//Note @유영선  3초간 메테오를 조준 합니다.
		if(curTimer - _prevTime < 3000)
		{
			aimMeteo();
		}
		//Note @유영선 1초간 메테오의 경고창을 출력 합니다
		else if(curTimer - _prevTime > 3000 && curTimer - _prevTime < 5000)
		{
			drawWarrning();
		}
		//Note @유영선 메테오를 발사합니다.
		else
		{
			shootMeteo();	
		}
	}
			
	if(this.objectType != ObjectType.OBSTACLE_IDLE)
	{
		autoMoving();
	}
}

* aimMeteo : 적의 위치를 추적
* drawWarrnig : 경고창 출력
* ShootMeteo : 메테오 발사
* autoMoving : 발사된 메테오 이동
```