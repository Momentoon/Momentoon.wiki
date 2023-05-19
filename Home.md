 

![image](https://user-images.githubusercontent.com/76732778/227879464-4bdc0ae9-971d-4ae7-8c44-62554855139f.png)


Welcome to the Momentoon wiki!
 

***  
![image](https://user-images.githubusercontent.com/76732778/227906484-36eb3a9d-6bcf-40ed-a671-d100042e4b0b.png)



Our project, Momentoon is A platform application that filter our real-life camera pictures into cartoon-like pictures.
 ![image](https://user-images.githubusercontent.com/76732778/227925307-9a231708-6905-4e06-8796-3d7868755ad4.png)

Also, user can edit their photo, publish their unique cartoon so shear their memory.  
![image](https://user-images.githubusercontent.com/76732778/227906767-9715c311-2920-456a-a4ed-a4319a58bcd6.png)
 
people can follow and see their followed user's activities, as platform does.

***
### Demo video
https://www.youtube.com/watch?v=sWw9wVSz1DU

***
### Presentation video
https://www.youtube.com/watch?v=y8q5Sd5OJos

***
 ### Frontend Component Structure
[[Frontend Component Structure]]

***
 ### Troubleshooting
[[Troubleshooting]] 
***
 ### FaQs
[[FaQ]]
***

### Usage
[[Usage]]
***
### Used Deep learning Model
[[Used Deep learning Model]] 

* AnimeGAN Model


    We used PyTorch version of AnimeGAN. AnimeGAN can be found [here](https://github.com/TachibanaYoshino/AnimeGAN), also its pytorch version cab be         
    found [here](https://github.com/ptran1203/pytorch-animeGAN). 


* The model we trained


    The AnimeGAN model can train the model from the beginning with a new dataset, and we have created [Windbreaker](https://comic.naver.com/webtoon/list?titleId=602910&weekday=mon) dataset to train the 
    model and add it to the model list.


  ![image](https://user-images.githubusercontent.com/95958894/232944748-fc8cd8b5-b918-454f-a4be-e1826abe1ecb.png)




* Also, we used [FacialCartoonization](https://github.com/SystemErrorWang/FacialCartoonization).  FacialCartoonization Copyright is (C) Xinrui Wang All rights reserved. Licensed under the CC BY-NC-SA 4.0. 
***
### Momentoon Demo Filter
1. Download the API folder.

3. Modify the absolute path at testinput.py to the downloaded folder path

4. Execute cmd to navigate to the path of the downloaded folder.

5. If you have navigated to the folder path, enter "python3 app.py" and press Enter.

6. If you see an HTTP address, please access the website using the provided HTTP address.

7. Main page

8. Click the "파일 업로드" (Uploading page)

    ※ When uploading a picture, please rename the image file to have a format like "temp1.png".

    ※ The range of numbers should be from 1 to 4 when renaming the image file.

9. Click the "제출" button and wait for the image to be filtered.

10. Click the "홈페이지" and click "파일 목록" for checking results.


***
### Used Libraries
[[Used Libraries]]
***
### License
 
Available for non-commercial purposes CC BY-NC-SA 4.0.

