
```java
Noty.init(MainActivity.this, "No internet connection!", rl,
                Noty.WarningStyle.SIMPLE)
                .setAnimation(Noty.RevealAnim.SLIDE_UP, Noty.DismissAnim.BACK_TO_BOTTOM, 400,400)
                .setWarningInset(0,0,0,0)
                .setWarningBoxRadius(0,0,0,0)
                .show();
```