1) 3라운드 보스 모습  
![1] (http://i.imgur.com/FCO2OkR.gif)

***

2) 보스 부하 등장

``` .actionscript
/**
 * 
 * @param subNum 부하의 개수
 * 부하의 개수의 따라 부하를 생성 후 addchild
 */		
private function createSubBoss(subNum : Number):void
{
	for(var i : Number =0; i < subNum ; i++)
	{
		_subBossVector.push(new ThreeRoundSubBoss(this,GameTexture.boss3Object,10,30,new BulletManager(ObjectType.ENEMY_BULLET_IDLE, 1, GameTexture.bullet[8]),_stage));
				
		_subBossVector[i].width = Framework.viewport.width/4;
		_subBossVector[i].height = Framework.viewport.width/4;
				
		_subBossVector[i].initSubBoss(i*_subBossVector[i].width, this.height*1.2);
		_subBossVector[i].addHPBar();
		_stage.addChild(_subBossVector[i]);
	}
	sSubBossCnt = 4;
}

* 서브 보스 4마리 생성
* 각각 서브 보스는 메인 보스와 마찬가지로 보스 오브젝트를 상송
* 체력 게이지도 각각 생성
```

***

3) 서브보스의 공격 패턴

``` .actionscript
/**
 * 미사일 발사 패턴을 조절하는 함수 
 */		
public override function shotBullet():void
{
	if(bossHp <= 0)
	{
		return;
	}
			
	var bulletX:Number = 0;
	var bulletY:Number = 0;
	var bulletSpeed:Number = 0;
	var currentTime:Number = 0;
		
	if(_warrningFlag == false)
	{
		_prevTime = UtilFunction.random(0, 10000,1);
		if(_prevTime > 9900)
		{
			bulletX = this.x + this.width / 2;
			bulletY = this.y;
			_warrning = new Image(bulletX, bulletY, GameTexture.meteorWarning);
			_warrning.width = Framework.viewport.width/10;
			_warrning.height = Framework.viewport.width/10;
			_stage.addChild(_warrning);
			_warrningFlag = true;
			_prevTime = getTimer();
		}
	}
				
	else	
	{
		currentTime = getTimer();
		if(currentTime - _prevTime > 2000)
		{
			bulletX = this.x;
			bulletY = this.y + this.height;
					
			shooting(bulletX, bulletY);
			_stage.removeChild(_warrning, true);
			_warrningFlag = false;
		}
	}
}

* 3라운드 보스의 4명의 서브 보스의 공격 패턴
* 랜덤 확률에 따라 레이져 미사일 발사
* 미사일은 매우 빠른 속도로 발사하기 때문에 경고창 표시
* 경고 후 빠른 레이져 미사일 발사
```

***

4) 모든 서브 보스 사망 후 미리 정해둔 궤적에 따라 보스가 움직임

``` .actionscript
trackingVector = new Vector.<Vector.<Point>>;
	trackingVector[MOVING_PHASE_1] = new Vector.<Point>;
			
	var movex : Number = this.x;
			
	while(movex >= 0)
	{
		trackingVector[MOVING_PHASE_1].push(new Point(movex-=Framework.viewport.height/1000, this.y));
	}
			
	trackingVector[MOVIEG_PHASE_2] = new Vector.<Point>;
	Tracking.minuscurveTraking(this.width, this.height, trackingVector[MOVIEG_PHASE_2]);
	bossMovingPhase = MOVING_PHASE_1;

* 이차원 벡터를 이용하여 보스의 궤적을 미리 생성
* 첫 번째 궤적은 중앙에서 x =0 으로 이동
* 두 번째 궤적은 포물선 운동을 하면서 보스가 좌우로 이동
```