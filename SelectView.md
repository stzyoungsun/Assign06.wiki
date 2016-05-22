1) GameSetting 로드

``` .actionScript
_sceneSetting = GameSetting.instance.roundStateArray.Scene[viewNum];

* GameSettiong에 저장 되어있는 View 정보를 로드  

* ViewNum : SelectView에서 한 화면의 단위 예(1~5 라운드는 OneVeiw)  

```

2) SelectVeiw 화면 안의 버튼

![1] (http://i.imgur.com/63Vukih.jpg)

* 저작권 sundaytoz

* _decoClip : 화면을 단순히 꾸미기 위한 클립

* _nextButton : 다음 View로 넘기기 위한 버튼

* _prevButton : 이전 View로 돌아가기 위한 버튼

* _storeButton : 상점을 열기 위한 버튼

* 각각의 Round 버튼 : 게임을 시작 하기 위한 버튼

***

3) RoundButton 

* 각각의 버튼을 클리 시 상태에 맞는 메세지 박스 출력
(이미지)

***

4) ItemWindow

``` .actionscript
private function drawtext(enumItem:Number):void
{
	switch(enumItem)
	{
		case ITEM_COIN:
		{
			itemTextField.text = String(SelectView.sgameTotalGold);
			GameSetting.instance.roundStateArray.GameTotalGold = SelectView.sgameTotalGold; 
			break;
		}
					
		case ITEM_WING:
		{
			_itemTextField.text = String(SelectView.sgameWingCount);
			GameSetting.instance.roundStateArray.GameWing = SelectView.sgameWingCount; 
			break;
		}
	}
}

* drawtext를 render에서 지속적으로 확인하여 게임내 재화 coin과 wing의 상태를 검사하여 itemwindow에 출력합니다.

```

***

5) Store

* Buy Wing : 게임을 할 수 있는 재화를 구매
* Charge Free Coin : 게임내 재화들이 부족하여 게임을 진행 할 수 없을 경우를 대비해서 무료로 코인을 충전