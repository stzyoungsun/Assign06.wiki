1) 1 라운드 보스의 모습  
![1] (http://i.imgur.com/abRSrPi.gif)

***

2) 보스의 공격 패턴

``` .actionscript
case PHASE_1:
	var currentTime:Number = getTimer();
	if(currentTime - _prevTime > 250)
	{
		bulletX = this.x + this.width / 2;
		bulletY = this.y;
		// 각도를 플레이어 객체가 있는 위치를 조준하도록 설정
	       _shotAngle = Math.atan2(Player.currentPlayer.y - bulletY, Player.currentPlayer.x +              Player.currentPlayer.width  / 2 - bulletX) / Math.PI / 2;
		shooting(bulletX, bulletY, _shotAngle, _shotSpeed * 1.2);
		_prevTime = currentTime;
	}
	break;
case PHASE_2:
	var randomPosition:int = Math.random() * 3;
					
	if(randomPosition == 0) { bulletX = this.x; }
	else if(randomPosition == 1) { bulletX = this.x + this.width / 2; }
	else if(randomPosition == 2) { bulletX = this.x + this.width; }
					
	bulletY = this.y + this.height / 2;
	_shotAngle += 0.05;
	_shotAngle -= Math.floor(_shotAngle);
	shooting(bulletX, bulletY, _shotAngle, _shotSpeed);
	break;
case PHASE_3:
		bulletX = Math.random() * this.width;
		bulletY = this.y + this.height / 2;
		_shotAngle += 0.05;
		shooting(bulletX, bulletY, _shotAngle, _shotSpeed * 1.3);
		break;

* 체력 게이지에 따라 공격 패턴 결정
* PHASE 1 : 플레이어에 움직을에 따라 유도 미사일 발사
* PHASE 2 : 랜덤위치에 회전하는 미사일 발사
* PHASE 3 : 나선형 미사일 발사
```

***

3) 보스의 죽음

``` .actionscript
/**
 * 보스의 HP가 0이 되면 호출되는 메서드
 */
public override function dieBoss():void
{
	var currentTime:Number = getTimer();
	// 3초후 제거
	if(currentTime - _prevTime > 3000)
	{
		// 보스 자신을 제거
		_stage.objectType = ObjectType.ROUND_CLEAR;
		_stage.removeChild(this);
		_stage.resultTimer = getTimer();
		var item : ItemGroup = new ItemGroup(30,this.x, this.y,_stage);
		item.drawItem();
	}
}
* 보스가 체력이 0이 될 경우 3초 후에 사라지면서 아이템 재화를 뿌림
* var item : ItemGroup = new ItemGroup(30,this.x, this.y,_stage) -> 30개의 아이템을 랜덤으로 뿌림
```

***

4)미사일의 발사

``` .actionscript
/**
* 미사일을 발사 하는 함수 입니다. 미리 생성해 놓은 미사일을 선택하여 발사 합니다. 
*/		
public function shooting(x:Number, y:Number, shotAngle:Number, shotSpeed:Number) : void
{
	//Note @유영선 발사 할 미사일 번호를 저장하는 변수
	var bulletNum:Number = _bulletManager.bulletNumVector.pop();
	//Note @유영선 선택 된 미사일을 ENEMY_BULLET_MOVING 상태로 설정
	_bulletManager.bulletVector[bulletNum].objectType = ObjectType.ENEMY_BULLET_MOVING;
	//Note @유영선 선택 된 미사일을 적들의 위치에 따라 재설정 그리고 크거 조절
	_bulletManager.bulletVector[bulletNum].initBullet(x, y, Framework.viewport.width/30, Framework.viewport.width/30, shotAngle, shotSpeed);
	//Note @유영선 round의 stage에 addChild
	_stage.addChild(_bulletManager.bulletVector[bulletNum]);	
	_bulletManager.bulletVector[bulletNum].visible = true;
}

* 미리 생성해 둔 _bulletManager의 bulletVector를 이용하여 한 번의 함수 호출에 한개의 미사일을 발사
```