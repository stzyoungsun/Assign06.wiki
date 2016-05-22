1) 적 개의 모습  
![1] (http://i.imgur.com/rsFlaNZ.png)

***

2) 개의 특징

* 3의 체력을 가짐 
* 플레이어의 위치에 따라 한발의 미사일을 발사

***

3) 유도 미사일

``` .actionscript
/**
 *미사일을 발사 하는 함수 입니다. 미리 생성해 놓은 미사일을 선택하여 발사 합니다. 
 */		
public function shooting() : void
{
	var bulletX : Number= this.x + this.width / 2;
	var bulletY : Number= this.y;
	//Note @유영선  플레이어가 발사 속도를 조절
	if(shootFlag == false)
	{
		//Note @유영선 발사 할 미사일 번호를 저장하는 변수
		var bulletNum : Number = _bulletManager.bulletNumVector.pop();
		//Note @유영선 선택 된 미사일을 ENEMY_BULLET_MOVING 상태로 설정
		_bulletManager.bulletVector[bulletNum].objectType = ObjectType.ENEMY_BULLET_MOVING;
				
		var _shotAngle : Number = Math.atan2(Player.currentPlayer.y - bulletY, Player.currentPlayer.x + Player.currentPlayer.width / 2 - bulletX) / Math.PI / 2;
		//Note @유영선 선택 된 미사일을 적들의 위치에 따라 재설정 그리고 크거 조절
		_bulletManager.bulletVector[bulletNum].initBullet(bulletX,bulletY,this.width/3,this.height/3,_shotAngle,Framework.viewport.height/80);
		//Note @유영선 round의 stage에 addChild
		_stage.addChild(_bulletManager.bulletVector[bulletNum]);	
		shootFlag = true;
	}
}

* 미리 생성해둔 _bulletManager.bulletVector를 이용하여 한발의 미사일을 장전
* 등장과 동시에 플레이어의 위치로 한발의 미사일을 발사
```