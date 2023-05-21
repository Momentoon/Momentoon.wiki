## Introduce
    
* We created an API for the image-to-webtoon conversion part of the Momentoon project, so that other people can easily experience it.

* Since the Momentoon project is based on Python, We used Flask to create the API.




## Operation mechanism
1. Run the API server and have the user access the HTPP address to request image upload.

2. When an image upload request is received, 'app.py' executes 'testinpu.py' to retrieve the image from the upload folder and perform filtering.

3. The image with completed filtering is saved in the results folder, and the results can be viewed on the '파일 목록' page.




## How to use

1. Download the API folder.

   https://github.com/Momentoon/Momentoon_API

3. Modify the absolute path at testinput.py to the downloaded folder path

    ![image](https://github.com/Momentoon/Momentoon/assets/95958894/610e13ac-2953-435d-b7bd-acec1167ded8)
    ![image](https://github.com/Momentoon/Momentoon/assets/95958894/99aaef80-0ce3-4e41-a30d-2af8177d3ee8)

4. Execute cmd to navigate to the path of the downloaded folder.

    ![image](https://github.com/Momentoon/Momentoon/assets/95958894/20750141-7e54-4944-a8be-917c4bb1ea6c)

5. If you have navigated to the folder path, enter "python3 app.py" and press Enter.

    ![image](https://github.com/Momentoon/Momentoon/assets/95958894/f65ce7dc-1529-4deb-b4b7-c6428b40a7ca)

6. If you see an HTTP address, please access the website using the provided HTTP address.

7. Main page
   
    ![image](https://github.com/Momentoon/Momentoon/assets/95958894/2a226076-6c2f-4381-a41c-405f3ca3e0f5)

8. Click the "파일 업로드" (Uploading page)

    ※ When uploading a picture, please rename the image file to have a format like "temp1.png".

    ※ The range of numbers should be from 1 to 4 when renaming the image file.
 
    ![image](https://github.com/Momentoon/Momentoon/assets/95958894/c511f8da-98d5-43e9-a7cc-16dc7d3a84a4)


9. Click the "제출" button and wait for the image to be filtered.

10. Click the "홈페이지" and click "파일 목록" for checking results.

    ![image](https://github.com/Momentoon/Momentoon/assets/95958894/e6fe4a63-cfce-41ab-bc15-53ec945f8291)
