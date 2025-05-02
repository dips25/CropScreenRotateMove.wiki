Welcome to the CropScreenRotateMove wiki!

## Add it in your root settings.gradle at the end of repositories:

<code> ```dependencyResolutionManagement 
{ 
repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS) 
repositories {
 mavenCentral() 
 maven { url 'https://jitpack.io' } 
} 
} ```</code>

### Add the dependency

`dependencies {`
	        `implementation 'com.github.dips25:CropScreenRotateMove:v1.0-beta'`
	     `}`

### Use in Manifest(keep width/height wrap_content always)

`* <activity`
`*             android:name="com.layout.swiiiipe.myapplication.CropActivity"`
`*             android:exported="true">`

`*         </activity>`


### Add in activity/fragment/dialog

 `bp = findViewById<BottleProgress>(R.id.bottle_progress)`

        `//set the colors(default blue)`
        `bp!!.setColors(intArrayOf(android.R.color.holo_purple`
            `,android.R.color.holo_red_dark`
            `,android.R.color.holo_green_light))`

### Start the Activity

![Screenshot_20250502_111127](https://github.com/user-attachments/assets/6a4253ff-db0a-4e59-8d68-f53ef52ce7bf)
![Screenshot_20250502_111143](https://github.com/user-attachments/assets/92036971-373b-4df0-b76b-a6324b28ff7e)
![Screenshot_20250502_111217](https://github.com/user-attachments/assets/fbdf2d52-ad69-4ec5-bbc1-d6eae0362ef4)
![Screenshot_20250502_111033](https://github.com/user-attachments/assets/1cdd2413-371f-46af-8cf7-3c4351a85c1c)`

