## config.xmlを編集

```diff
<platform name="ios">
    <allow-intent href="itms:*" />
    <allow-intent href="itms-apps:*" />
+   <splash src="./www/img/image-for-iPhone4.png" width="640" height="960"/>
+   <splash src="./www/img/image-for-iPhone5.png" width="640" height="1136"/>
+   <splash src="./www/img/image-for-iPhone6.png" width="750" height="1334"/>
+   <splash src="./www/img/image-for-iPhone6plus.png" width="1242" height="2208"/>
</platform>
```