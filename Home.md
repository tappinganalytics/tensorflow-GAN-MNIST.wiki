Welcome to the tensorflow-GAN-MNIST wiki!

The following is from [this ML Note Medium blog](https://medium.com/雞雞與兔兔的工程世界/機器學習-ml-note-generative-adversarial-network-gan-生成對抗網路-c672125af9e6).

# Generative Adversarial Network 

Reference: [“Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks”](https://arxiv.org/abs/1511.06434v2)


## GAN Basic Flow Chart
上面的Flow是一個最基本的GAN的Flow，可以看出GAN中有二個Neural Network需要去Train，接下來我就來介紹Discriminator跟Generator這二個神經網路應該要怎麼去訓練。

## Discriminator Network(鑑別器網路)
鑑別器網路簡單一點說明的就是，訓練出一個Neural Network可以分辨偽造出來的圖跟真實的圖，那要怎麼訓練這個網路呢？我自己畫了用以下的圖來理解。

## Discriminator NN training
沒錯，就是很直觀的，我們把Generator出來的圖標記為0(fake image)，然後把真實的圖標記為1，這樣的training data 丟進我們的Discriminator Network做訓練，這就是每一次Discriminator訓練的步驟了，接下來我們來看Generator怎麼做，然後再把二個連結再一起。

## Generator Network (生成器網路)
生成器網路的概念也很簡單，就是要訓練出一個Neural Network可以讓Discriminator分辨出來的結果越接近真實(1)的結果越好，我畫了以下的圖來理解生成器網路的訓練方式。

## Generator NN training
從以上的圖中就可以知道，我們可以把Generator+ Discriminator看成是一個大的Neural Network，假設生成器是前5層的Neural，鑑定器是後5層的Neural，然後這個10層的Neural Network 預估出來的值越接近1越好，但是這裡我們只update Generator 的weight，Discriminator的Weight要Keep，這樣才可以用更新後 Generator出來的假圖在Discriminator上的值越接近真實的結果，我們可以用一個結論來表示，其實就是更新生成器的參數讓Discriminator接近真實的結果。

## GAN (Generative Adversarial Network)
我們可以從上面看出生成器跟鑑定器的參數要怎麼update，下面是論文中GAN的演算法

依照演算法上的Loss function，我統整了整個GAN的流程，希望可以更容易了解GAN的基本運作。

## GAN Training Flow Chart
G_Loss就是我們把生成器產生的偽造圖輸入進鑑定器中的輸出跟1的loss
D_Loss就是我們把生成器產生的偽造圖輸入進鑑定器中的輸出跟0的loss+真實的圖輸入進鑑定器中的輸出跟1的loss。
整個GAN的架構大概就是這樣，接下來就來實作啦!!!!!!

## MNIST 手寫數字 GAN TENSORFLOW 實作
[下面的CODE就是我用MNIST資料來實作GAN](https://github.com/super13579/tensorflow-GAN-MNIST/blob/master/GAN_MNIST.pyscript)

## Generator (生成器)
為4層網路，都為fully connect layer，input為1*100的random noise data，這裡要注意的是最後一層的activate function是用tanh

## Discriminator (鑑別器)
鑑別器也是4層網路，input為攤平的28*28的image data，也就是1*784的array，最後output layer出來的是鑑別圖片是真是否的預估值，每一層最後都會有個dropout防止overfitting的狀況 

## Save Image
生成16張假資料並save，就像這樣。

## Loss function跟訓練器的設定
這裡我們需要Generator先去產生一個假圖片，這裡我們把real跟fake的資料分開進鑑別器(discriminator)去預估出是真是假的預估值，這裡要注意的是D_fake那邊必須要開reuse，不然會有error(我當時debug超久…)，loss function就照論文上的演算法設定，前面都要加個負號，不加負號loss會出現nan的狀況。

## 開始訓練
接下來就是寫main function來訓練啦，可以直接看code，很直觀

## 結果
我們來看一下訓練200 epoch的狀況，看得出來越後面的epoch出來的圖像有越來越像mnist手寫資料
我們來看一下200 epoch 的loss 變化

## 總結
GAN是一個應用很廣的model，這篇文章介紹的只是最基本的一個GAN架構