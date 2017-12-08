<p align="center">
    <a href="https://play.google.com/store/apps/details?id=wanroj.supanat.pomodoro_knight">
    <img src="https://github.com/mildminihi/final_project_android/blob/master/art/featuregp.png" alt="feturephoto" height="400" width="1024">
    </a>
</p>

<p align="center">
    <img alt="logo" title="Google Play" src="https://github.com/mildminihi/final_project_android/blob/master/art/logo_final.png" height="100" width="100">
</p>
<p align="center">
  <a href="https://play.google.com/store/apps/details?id=wanroj.supanat.pomodoro_knight">
    <img alt="Google Play" title="Google Play" src="http://i.imgur.com/mtGRPuM.png" width="140">
  </a>
</p>


> เคยไหมกับการตั้งใจจะทำอะไรแล้วเกิดสมาธิหลุดกับสิ่งที่ทำอยู่เช่นกำลังอ่านหนังสือแต่เผลอแปปเดียวก็หยิบโทรศัพท์มาเล่น
> แอพพลิเคชั่นนี้จะช่วยให้คุณไม่หลุดโฟกัสไปจากสิ่งที่ทำอยู่แอพนั้นก็คือ Pomodoro Knight

ในปัจจุบันแอพพลิเคชั่นช่วยในการโฟกัสการทำงานอย่างเช่นพวกตระกูลPomodoro ก็มีเยอะแยะมากมายแต่ส่วนมากจะเป็นในรูปแบบเดิมๆใช้ไปนานๆก็เบื่อเราเลยคิดแอพพลิเคชั่นแบบผสมผสานระหว่าง Pomodoro และ RPG เข้าด้วยกันเพื่อให้การใช้งานแอพพลิเคชั่นไม่น่าเบื่อ

# Pomodoro Knight

## Function การทำงาน
* Login เข้าสู่ระบบผ่าน Facebook
* กำหนดชื่อตัวละครของเราได้
* สร้าง Task ในการจับเวลาได้
* กำหนดเวลาของแต่ละ Taskได้
* กำหนดชื่อของแต่ละTaskได้
* เก็บสถิติการใช้งานในแต่ละครั้ง
* นำสถิติไปเป็น Achievements
* แชร์ Achievement ลงFacebook

## Wire frame ของแอพ
![](https://github.com/mildminihi/final_project_android/blob/master/art/wireframe.PNG)

## การออกแบบหน้าจอ
ออกแบบด้วยความเรียบง่ายโดยใช้โทนสี ดำแดง เน้นใช้งานง่าย<br>
![Login](https://github.com/mildminihi/final_project_android/blob/master/art/login.PNG)<br>
หน้าแรกล้อคอินเข้าสู่ระบบผ่าน Facebook <br>
![main](https://github.com/mildminihi/final_project_android/blob/master/art/main.PNG)<br>
หน้า Profile แสดงรายละเอียดต่าง งานที่ทำเสร็จแล้ว งานที่กำลังจะทำทั้งหมด บอก rank และสามารถแชร์ขึ้น Facebook ได้ <br>
![menu](https://github.com/mildminihi/final_project_android/blob/master/art/menu.PNG)<br>
เมนูในการเลือกไปที่หน้าต่างๆ<br>
![list](https://github.com/mildminihi/final_project_android/blob/master/art/listfirst.PNG)<br>
หน้านี้ไว้เก็บรายละเอียดของ Task ต่างๆที่สร้างไว้ สามารถเพิ่ม หรือ ลบ Task ได้<br>
![create](https://github.com/mildminihi/final_project_android/blob/master/art/create.PNG)<br>
หน้าที่ใช้ในการสร้าง Task <br>
![time](https://github.com/mildminihi/final_project_android/blob/master/art/timerhave.PNG)<br>
หน้าที่ใช้ในการทำ task ตามเวลาที่กำหนดไว้โดยจะมีเสียงแจ้งเตือนเวลาเสร็จ

## API ที่ใช้
* Login Facebook : https://developers.facebook.com/docs/facebook-login/android<br>
    ````loginButton.registerCallback(callbackManager, new FacebookCallback<LoginResult>() {
            @Override
            public void onSuccess(LoginResult loginResult) {
                handleFacebookAccessToken(loginResult.getAccessToken());
            }

            @Override
            public void onCancel() {
                Toast.makeText(getApplicationContext(), R.string.cancel_login, Toast.LENGTH_SHORT).show();
            }

            @Override
            public void onError(FacebookException error) {
                Toast.makeText(getApplicationContext(), R.string.error_login, Toast.LENGTH_SHORT).show();
            }
        });
* Share Facebook : https://developers.facebook.com/docs/sharing/android <br>
    ````private void createShareIntent(Uri uriImage) {
        Intent shareIntent = new Intent(Intent.ACTION_SEND);
        shareIntent.setType("image/*");
        shareIntent.putExtra(Intent.EXTRA_STREAM, uriImage);
        try {
            startActivity(Intent.createChooser(shareIntent, " How do you want to share? "));
        } catch (ActivityNotFoundException e) {
        }
    }
* Firebase authen : https://firebase.google.com/docs/auth/android/start/<br>

## ชุดการทดสอบ
* ชุดการทดสอบ Validate input ในหน้า Create Tasks
* ชุดการทดสอบ สุ่มเลขการทำงานเสร็จสิ้น(Tasks Done) ตั้งแต่ 1 - 100 มา 21 จำนวน เพื่่อดูว่า Rank ที่ได้จะถูกต้องไหม
* UI Testing

## APK Download
https://drive.google.com/file/d/1d8_fTPLXVsaf-b-cpXfktJQnYwrMlOe5/view?usp=sharing

## Avialable on Google Play
https://play.google.com/store/apps/details?id=wanroj.supanat.pomodoro_knight

## Video Presentation
https://youtu.be/Uwqfib3FDHw

## Video Review
https://www.youtube.com/watch?v=MwtAEeNIGro&feature=youtu.be

## Video Monkey Test
    $adb shell monkey -p wanroj.supanat.pomodoro_knight -s 01418546 10000
https://www.youtube.com/watch?v=LdXvwrn6SZw