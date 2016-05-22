1) 적 돼지의 모습  
![1] (http://i.imgur.com/98KMeQL.png)

***

2) 돼지의 특징
  
* 1의 체력을 가짐 
* 사망시 미사일 한발 발사

***

3) 사망시 미사일 발사

``` .actionscript
if(enemyHP == 0)
{

    if(this._pEnemyType == EnemyObjectUtil.ENEMY_PIG) (this as EnemyPig).shooting()
					
}

* EnemyObject 클래스에서 적의 체력이 0일경우 Enemypig의 Shooting 함수 호출

/**
 *미사일을 발사 하는 함수 입니다. 미리 생성해 놓은 미사일을 선택하여 발사 합니다. 
 */		
public function shooting() : void
{
	//Note @유영선 발사 할 미사일 번호를 저장하는 변수
	var bulletNum : Number = _bulletManager.bulletNumVector.pop();
	//Note @유영선 선택 된 미사일을 ENEMY_BULLET_MOVING 상태로 설정
	_bulletManager.bulletVector[bulletNum].objectType = ObjectType.ENEMY_BULLET_MOVING;
	//Note @유영선 선택 된 미사일을 적들의 위치에 따라 재설정 그리고 크거 조절
	_bulletManager.bulletVector[bulletNum].initBullet(this.x+this.width/3,this.y,this.width/3, this.height/3);
	//Note @유영선 round의 stage에 addChild
	_stage.addChild(_bulletManager.bulletVector[bulletNum]);	
}

* 미리 생성해둔 한발의 미사일을 사망시 발사
```