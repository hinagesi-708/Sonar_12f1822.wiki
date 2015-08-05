Welcome to the Sonar_12f1822 wiki!
 20mm ~ 300mm    cmSonar
300mm ~ 50000mm  mmSonar
で計測した値をi2cで送るslaveプルグラムである．
このアドレスは ***** である．

 x < 20   -> don't care
 x > 5000 -> 5000

                 __________  
           Vdd---|1   ●   8|---Vss         
  (RA5)mmSonar---|2       7|---cmSonar(RA0)
        (RA4)×---|3       6|---SCL(RA1)    
        (RA3)×---|4       5|---SDA(RA2)    
                 ==========         
                   ピン配置

送られるデータは2byteで，距離を表す数値を上位8bit,下位8bitに分けて送信する．
そのため送るデータ形式は unsigned int であり，
受け取る側の変数も unsigned intにしなければいけないことに注意してもらいたい．

time_outの処理(111行目と124行目)をコメントアウトしているので，早急に値を計算し実装する必要があるだろう．
(2015-08-05 13:29 現在)