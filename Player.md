1) 플레이어 모습  
![1] (http://i.imgur.com/lBAIHNI.gif)

***

2) 플레이어 특징  
* 플레이어는 애사심을 담아 애니팡 마오 케릭터로 사용
* 마오가 춤을 추는 모습으로 계속 움직임
* 각각 상태에 맞는 이미지 출력
* 충돌시 진동
* 사망시 선택 창으로 이동

***

3) 플레이어 상태  
* this.objectType = 
* ObjectType.PLAYER_GENERAL       //플레이어 일반 상태
* ObjectType.PLAYER_COLLISION     //플레이어가 다른 오브젝트랑 충돌시
* ObjectType.PLAYER_SHIELD_MODE   //플레이어가 충돌 후 잠시 동안 무적 상태 

4) render()

``` .actionscript
/**
 * 상태에 맞게 플레이어 객체와 플레이어 미사일을 그려주는 함수입니다.
 */		
public override function render():void
{
	super.render();
			
	if(GameSetting.instance.pause) return;
			
	var curTimerBullet:int = getTimer();
			
	//Note @유영선  플레이어가 발사 속도를 조절
	if(curTimerBullet - _prevTime > 100)
	{
		if(_stage.objectType != ObjectType.ROUND_IDLE)
		{
			shooting();
		}
		_prevTime = getTimer();
	}
			
	//Note @유영선 슈퍼파워 모드 일 경우 플레이어 케릭이 커짐
	if(PlayerState.sSuperPowerFlag == false)
	{
		this.width = Framework.viewport.width/8;
		this.height = Framework.viewport.height/8;
	}
	else
	{
		this.width = Framework.viewport.width/3;
		this.height = Framework.viewport.height/3;
	}
			
	//@Note 유영선  플레이어가 충돌 되었을 때 체력을 감수
	if(this.objectType == ObjectType.PLAYER_COLLISION)
	{
		if(PlayerState.sSuperPowerFlag == false)
		{
			_shieldTime = getTimer();
					
			if(GameSetting.instance.vibration)
			{
				var vibe:Vibration;
						
				if (Vibration.isSupported)
				{
					vibe = new Vibration();
					vibe.vibrate(1000);
				}
			}
					
			this.objectType = ObjectType.PLAYER_SHIELD_MODE;
			PlayerState.sPlayerHeart--;
		}
		else
		{
			this.objectType = ObjectType.PLAYER_GENERAL;
		}
	}

* 플레이어 상태 플래그에 따라 플레이어를 조절
* PlayerState 객체를 이용하여 플레이어의 체력, 파워 등을 조절
* 파워가 가득 창 경우 슈퍼파워모드 발동 (케릭이 커지고 속도가 빨라지고 무적 상태)
```