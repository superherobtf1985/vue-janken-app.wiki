# コードの中身

## 敵の手
じゃんけんが実行される前と後で相手の手をアニメーションするかどうか変えるため分けた。
```
<div class="enemyHand">                                                                                                      
  <div v-if="finish">                                                                                                                                      
    <img :src="enemyHandImage">                                                                                              
  </div>                                                                                                                     
  <div v-else>                                                                                                                                              
    <img class="animation" src="img/rock.jpeg">                                                                              
    <img class="animation scissors" src="img/scissors.jpeg">                                                                 
    <img class="animation paper" src="img/paper.jpeg">                                                                       
  </div>
</div>
```

## 自分の手
clickしたらfightメソッドを発火
```
<div class="myHands">                                                                                                        
  <img class="hand" src="img/rock.jpeg" @click="fight('rock')">                                                              
  <img class="hand" src="img/scissors.jpeg" @click="fight('scissors')">                                                      
  <img class="hand" src="img/paper.jpeg" @click="fight('paper')">
</div>
```

## 敵の手をランダムに決める
0, 1, 2のいずれかの数字をランダムに生成して、それを配列のインデックスとする
```
var index = Math.floor(Math.random() * Math.floor(3)); 
this.enemyHand = this.hands[index];
```

## 自分と相手の手を比較
```
if (myHand === this.enemyHand) {  
  this.result = 'あいこ';
}
if (myHand == 'rock' && this.enemyHand == 'paper') {                              
  this.result = 'まけ...';
}
if (myHand == 'scissors' && this.enemyHand == 'rock') {
this.result = 'まけ...';
}
if (myHand == 'paper' && this.enemyHand == 'scissors') {
  this.result = 'まけ...';
}
if (myHand == 'rock' && this.enemyHand == 'scissors') {
  this.result = 'かち!';
}
if (myHand == 'scissors' && this.enemyHand == 'paper') {
  this.result = 'かち!';
}
if (myHand == 'paper' && this.enemyHand == 'rock') {                              
  this.result = 'かち!';
}
```

## CSSアニメーション
```
.animation {
  animation-name: img;
  animation-duration: 0.3s;
  animation-iteration-count: infinite;
  opacity: 0;
}

@keyframes img {
  0% {
    opacity: 0;
  }
  25% {
    opacity: 1;
  }
  50% {
    opacity: 0;
  }
}
```

## グーチョキパーを連続的に表示
`animation-delay` をチョキに0.1s, パーに0.2sで指定した