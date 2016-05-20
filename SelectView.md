1) GameSetting 로드

``` .actionScript
_sceneSetting = GameSetting.instance.roundStateArray.Scene[viewNum];

* GameSettiong에 저장 되어있는 View 정보를 로드

* ViewNum : SelectView에서 한 화면의 단위 예(1~5 라운드는 OneVeiw)

```

2) SelectVeiw 화면 안의 버튼

(이미지)

* _decoClip : 화면을 단순히 꾸미기 위한 클립

* _nextButton : 다음 View로 넘기기 위한 버튼

* _prevButton : 이전 View로 돌아가기 위한 버튼

* _storeButton : 상점을 열기 위한 버튼

* 각각의 Round 버튼 : 게임을 시작 하기 위한 버튼

3) RoundButton 

* 각각의 버튼을 클리 시 상태에 맞는 메세지 박스 출력
(이미지)

4) ItemWindow

* Coin : 

5) Store

* Buy Wing : 게임을 할 수 있는 재화를 구매