Androidの場合はiOSとは異なり、デフォルトでスプラッシュ画面が表示されない。
まずデフォルトのスプラッシュ画面を表示させる設定をし、それから任意の画像を設定する。

### スプラッシュ画面を表示させる設定

#### cordova-plugin-splashscreenを追加

```diff
$ cordova plugin add cordova-plugin-splashscreen
```

#### config.xmlを編集

```diff
+ <preference name="SplashScreen" value="screen" />
</widget>
```

これでデフォルトの画像(www/img/logo.png)が表示されるはず。

### 任意のスプラッシュ画像を表示させる方法

#### config.xmlを編集

```diff
<platform name="ios">
    <allow-intent href="itms:*" />
    <allow-intent href="itms-apps:*" />
</platform>
+<platform name="android">
+    <splash src="./www/img/splash-image-land-hdpi.png" density="land-hdpi"/>
+    <splash src="./www/img/splash-image-land-ldpi.png" density="land-ldpi"/>
+    <splash src="./www/img/splash-image-land-mdpi.png" density="land-mdpi"/>
+    <splash src="./www/img/splash-image-land-xhdpi.png" density="land-xhdpi"/>

+    <splash src="./www/img/splash-image-port-hdpi.png" density="port-hdpi"/>
+    <splash src="./www/img/splash-image-port-ldpi.png" density="port-ldpi"/>
+    <splash src="./www/img/splash-image-port-mdpi.png" density="port-mdpi"/>
+    <splash src="./www/img/splash-image-port-xhdpi.png" density="port-xhdpi"/>
+</platform>
```

### スプラッシュ画面を表示する時間を設定する

## config.xmlを編集

以下の形で、ミリ秒で指定する。デフォルト値は3000。(3秒)

```xml
<preference name="SplashScreenDelay" value="1000" /> <!-- 1秒 -->
```

その他の設定については、READMEを参照。 -> ```/path/to/cordova-project/plugins/cordova-plugin-splashscreen/doc/ja```/README.md


もしくは、https://github.com/apache/cordova-plugin-splashscreen