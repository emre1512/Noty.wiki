```java

    /*
    * Adds tap listener to the dialog. 
    */
    public Noty setTapListener(TapListener listener){ }

    /*
    * Adds click listener to the button. 
    */
    public Noty setClickListener(ClickListener listener){ }

    /*
    * Returns animation states. 
    */
    public Noty setAnimationListener(AnimListener listener){ }

    /*
    * Sets dialog's height in dp. 
    */
    public Noty setHeightDp(int warningHeight){ }

    /*
    * Sets dialog's width in dp. 
    */
    public Noty setWidthDp(int warningWidth){ }

    /*
    * Sets dialog's alpha. (0.0 - 1.0) 
    */
    public Noty setAlpha(float alpha){ }

    /*
    * Sets dialog's height with LayoutParams if you need WRAP_CONTENT or MATCH_PARENT. 
    */
    public Noty setHeight(ViewGroup.LayoutParams lp){ }

    /*
    * Sets dialog's width with LayoutParams if you need WRAP_CONTENT or MATCH_PARENT. 
    */
    public Noty setWidth(ViewGroup.LayoutParams lp){ }

    /*
    * Enable/disable tap to dismiss feature of dialog. (Has no effect on the button) 
    */
    public Noty tapToDismiss(boolean tapToDismiss){ }

    /*
    * Sets the animation type and animation duration of dialog. 
    * If NO_ANIM is used, revealTime and dismissTime won't have any effect.   
    */
    public Noty setAnimation(RevealAnim reveal, DismissAnim dismiss, int revealTime, int dismissTime){ }

    /*
    * Sets the radius of dialog's corners. 
    */
    public Noty setWarningBoxRadius(float topLeftRadius, float topRightRadius,
                                    float bottomLeftRadius, float bottomRightRadius){  }

    /*
    * Sets the shadow color of dialog. 
    */
    public Noty setShadowColor(String htmlColor){ }

    /*
    * Sets the background color of dialog. 
    */
    public Noty setWarningBoxBgColor(String htmlColor){ }

    /*
    * Sets the color of dialog when tapped. Disabeling tapToDismiss has no effect on this.
    * If you don't want to change color when tapped, then give this color same with the background color.
    */
    public Noty setWarningTappedColor(String htmlColor){ }

    /*
    * Sets the shadow radius and offsets.  
    */
    public Noty setWarningBoxShadow(float shadowRadius, float shadowOffsetX, float shadowOffsetY, String color){ }

    /*
    * Sets the insets of dialog. If insets are 0, then shadows cannot be seen. 
    * Increasing the insets makes shadows reveal behind the dialog.   
    */
    public Noty setWarningInset(float warningInsetLeft, float warningInsetUp, 
                                float warningInsetRight, float warningInsetBottom){ }

    /*
    * Enables/disable the shadow. 
    */
    public Noty hasShadow(boolean hasShadow){ }

    /*
    * Sets the position of dialog. Position can be TOP, CENTER and BOTTOM.
    * But the exact position can be achieved by giving margins if you want. 
    */
    public Noty setWarningBoxPosition(WarningPos position){ }

    /*
    * Sets the paddings of dialog. 
    */
    public Noty setWarningBoxPaddings(int left, int top, int right, int bottom){ }

    /*
    * Sets the margins of dialog. 
    */
    public Noty setWarningBoxMargins(int left, int top, int right, int bottom){ }

    public Noty setWarningText(String warningMessage){
        this.warningMessage = warningMessage;
        this.tvWarning.setText(warningMessage);
        return this;
    }

    public Noty setWarningTextStyle(TextStyle textStyle){
        this.warningTextStyle = textStyle;
        if(textStyle == TextStyle.NORMAL) this.tvWarning.setTypeface(null, Typeface.NORMAL);
        else if(textStyle == TextStyle.ITALIC) this.tvWarning.setTypeface(null, Typeface.ITALIC);
        else if(textStyle == TextStyle.BOLD_ITALIC) this.tvWarning.setTypeface(null, Typeface.BOLD_ITALIC);
        else this.tvWarning.setTypeface(null, Typeface.BOLD);
        return this;
    }

    public Noty setWarningTextSizeDp(float size){
        this.warningTextSize = size;
        this.tvWarning.setTextSize(dpToPx(size));
        return this;
    }

    public Noty setWarningTextSizeSp(float size){
        this.tvWarning.setTextSize(TypedValue.COMPLEX_UNIT_SP, size);
        this.warningTextSize = this.tvWarning.getTextSize();
        return this;
    }

    public Noty setWarningTextAlign(int align){
        this.warningTextAlign = align;
        this.tvWarning.setGravity(align);
        return this;
    }

    public Noty setWarningTextColor(String htmlColor){
        this.warningTextColor = htmlColor;
        this.tvWarning.setTextColor(Color.parseColor(htmlColor));
        return this;
    }

    public Noty setWarningTextFont(String fontPath){
        this.warningTextFont = Typeface.createFromAsset(context.getAssets(),fontPath);
        Typeface font = Typeface.createFromAsset(context.getAssets(),fontPath);
        this.tvWarning.setTypeface(font);
        return this;
    }

    public Noty setWarningTextMaxLines(int lines){
        this.warningTextMaxLines = lines;
        this.tvWarning.setMaxLines(lines);
        return this;
    }

    // ===================== \\
    //    Action TextView    \\
    // ===================== \\

    public Noty setActionText(String actionMessage){
        this.actionText = actionMessage;
        tvAction.setText(actionMessage);
        return this;
    }

    public Noty setActionTextStyle(TextStyle textStyle){
        this.actionTextStyle = textStyle;
        if(textStyle == TextStyle.NORMAL) this.tvAction.setTypeface(null, Typeface.NORMAL);
        else if(textStyle == TextStyle.ITALIC) this.tvAction.setTypeface(null, Typeface.ITALIC);
        else if(textStyle == TextStyle.BOLD_ITALIC) this.tvAction.setTypeface(null, Typeface.BOLD_ITALIC);
        else this.tvAction.setTypeface(null, Typeface.BOLD);
        return this;
    }

    public Noty setActionTextSizeDp(float size){
        this.actionTextSize = size;
        this.tvAction.setTextSize(dpToPx(size));
        return this;
    }

    public Noty setActionTextSizeSp(float size){
        this.tvAction.setTextSize(TypedValue.COMPLEX_UNIT_SP, size);
        this.actionTextSize = this.tvAction.getTextSize();
        return this;
    }

    public Noty setActionTextColor(String htmlColor){
        this.tvAction.setTextColor(Color.parseColor(htmlColor));
        return this;
    }

    public Noty setActionFont(String fontPath){
        this.actionTextFont = Typeface.createFromAsset(context.getAssets(),fontPath);
        Typeface font = Typeface.createFromAsset(context.getAssets(),fontPath);
        this.tvAction.setTypeface(font);
        return this;
    }

    public Noty setActionMaxLines(int lines){
        this.actionTextMaxLines = lines;
        this.tvAction.setMaxLines(lines);
        return this;
    }

    public Noty setActionPressedColor(String htmlColor){
        this.actionTextPressedColor = htmlColor;
        return this;
    }

```java