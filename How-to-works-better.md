# How to choose model combination
There is no universal combination, need to be based on the scene and mosaic type, size, flexible selection of different model combinations, and with the choice of denoise, downscale and other functions.<br>
*The type of mosaic is very important. For the type of intense flicker and special noise currently there is no effective way to deal with.*

1. Basic idea.<br>

| | work |
| :-----:| :---- |
| ↓ | Super-Resolution|
| ↓ | denoise suppress flicker and noise|
| ↓ | secondary enhancement (to improve image resolution)|
| ↓ | choose whether to denoise again.
| ↓ | call tvai/veai(to improve detail and eliminate noise)|
| ↓ | and improve sharpness by UE model.|

1. 4X model stage.<br>
Basic process: TG-DE-(SE)-(DE)-(VEAI)-(UE). <br>
The disadvantage is that it has too many steps, takes too long, and easily causes image distortions.<br>

1. 8X model stage:<br>
The SuperResolution effect of the 8X model is very obvious and can use Simplified process.<br>
Basic process: 8X(DA)-(DE)(DS)-(TVAI/VEAI)-(UE)<br>
For some flicker and abnormal noise types, the basic process is: AF-DS-8X-DE(DS)-(TVAI/VEAI) -(UE)<br>
1. Others references:<br>
DA-DS-8X-(DE)-(TVAI/VEAI)-(UE)<br>
8X-DS-8X<br>

|Short| Model/Func|
| :-----:| :----: |
|TG|TG-STD,TG-AF1,TG-AF2,TG-8X|
|DA|TecoGAN-da|
|8X|Bvpp-8X|
|AF|TG-AF1,Bvpp-AF|
|DE|denoise|
|DS|downscale|
|UE|UE-4X|
|*()|*Optional|

# Does it make sense to reuse the base model?
In the 4X stage, it does not make sense to reuse the same model and does not enhance the actual effect.<br>
In the 8X stage, the reuse of 8X (DA) models can improve the image effect to some extent.