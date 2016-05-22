1) 모든 보스의 부모 클래스

* 미사일 조절    
* 체력 게이지  
* 충돌처리  
* 움직임 조절  
* 보스의 죽음 처리  

***

2) 미사일 조절  
``` .actionscript
/**
 * 미사일과 벽에 출동 미사일과 플레이어의 충돌을 검사하는 함수 입니다.
 */		
private function bulletFrame():void
{
	// 보스가 죽은 경우 바로 리턴한다
	if(_bossHp <= 0)
	{
		return;
	}
			
	for(var i:int = 0; i < _bulletManager.totalBullet; i++)
	{
      //Note @유영선 충돌 체크 매니져를 이용하여 벽과의 충돌과 미사일의 상태가 ENEMY_BULLET_COLLISION이면 stage에서 제거
		if((Collision.bulletToWall(_bulletManager.bulletVector[i])
			&& _bulletManager.bulletVector[i].objectType == ObjectType.ENEMY_BULLET_MOVING) 
			|| _bulletManager.bulletVector[i].objectType == ObjectType.ENEMY_BULLET_COLLISION)
		{
			_bulletManager.bulletVector[i].visible = false;
			_stage.removeChild(_bulletManager.bulletVector[i]);
			_bulletManager.bulletVector[i].objectType = ObjectType.ENEMY_BULLET_IDLE;
			_bulletManager.bulletNumVector.push(i);
		}
		else
		{
			//Note @유영선 충돌 상태가 아닐 경우 shootingState의 함수에 bulletstate 함수를 설정
			_bulletManager.bulletVector[i].shootingState(bulletState, i);
		}
	}
}
		
/**
 * 번호에 해당하는 미사일에 상태를 설정 합니다.
 * @param bulletNum 미사일 번호
 */
private function bulletState(bulletNum : Number) : void
{
	if(_bulletManager.bulletVector[bulletNum].objectType == ObjectType.ENEMY_BULLET_IDLE) return;
			
	var bullet:Bullet = _bulletManager.bulletVector[bulletNum];
	var radian:Number = bullet.angle * Math.PI * 2;
			
	if(_name == "ThreeRoundSubBoss")
	{
		bullet.width = Framework.viewport.width/5;
		bullet.height += Framework.viewport.height/10;
	}

	else
	{
		bullet.x += bullet.speed * Math.cos(radian);
		bullet.y += bullet.speed * Math.sin(radian);
	}

* bulletFrame() : 미사일의 상태를 체크 
 - _bulletManager.bulletVector[i].shootingState(bulletState, i) : 한개의 미사일 당 콜백 함수를 호출하여 미사일의 움직임 조절                
* bulletState : 한개의 미사일이 가지고 있는 콜백 함수 (미사일에 상태를 조절)
* 각각의 미사일들의 벽과의 충돌 플레이어와의 충돌을 체크하여 충돌되면 삭제처리
```

***

3) Render()

``` .actionscript
/**
 * 보스를 렌더링하는 메서드.<br/>
 * 1.Bullet 발사<br/>
 * 2.충돌 처리<br/>
 * 3.Bullet 검사<br/>
 * 4. moveFlag가 true일 경우 보스의 움직임을 처리합니다.
 * 이 네 가지를 반복적으로 수행한다.
 */
public override function render():void
{
	super.render();
			
	if(this.objectType == ObjectType.BOSS_DIE)
	{
		// 보스의 죽음 처리
		deleteHPBar();
		dieBoss();
		return;
	}
			
	if(GameSetting.instance.pause) return;
	//미사일 발사
	shotBullet();
	//충돌 처리
	processCollision();
			
	var currentTime:Number = getTimer();
	// 3초후 제거
			
	bulletFrame();
			
	if(_moveFlag == true)
		autoMovig();
				
			
	if(_bossHPbar != null)
	{
		_bossHPbar.hpBarInit(this);
		_bossHPbar.calcHP(maxBossHp,bossHp);
	}
		
			
}

* 보스의 체력에 따라 각각 보스의 죽음 함수 호출
* processCollision : 보스 미사일 충돌 처리
* bulletFrame : 보스 미사일의 관리
* _moveFlag 에 따라 보스의 움직임 관리
* 체력 게이지를 관리
```


