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

    public Noty setWarningBoxShadow(float shadowRadius, float shadowOffsetX, float shadowOffsetY, String color){
        int radius = dpToPx(shadowRadius);
        int x = dpToPx(shadowOffsetX);
        int y = dpToPx(shadowOffsetY);
        this.shadowRadius = shadowRadius;
        this.shadowOffsetX = shadowOffsetX;
        this.shadowOffsetY = shadowOffsetY;
        if(color == null){
            this.shapeDrawable.getPaint().setShadowLayer(radius, x, y, Color.parseColor(this.shadowColor));
        }else{
            this.shapeDrawable.getPaint().setShadowLayer(radius, x, y, Color.parseColor(color));
            this.shadowColor = color;
        }
        return this;
    }

    public Noty setWarningInset(float warningInsetLeft, float warningInsetUp, float warningInsetRight, float warningInsetBottom){
        this.warningInsetUp = warningInsetUp;
        this.warningInsetBottom = warningInsetBottom;
        this.warningInsetLeft = warningInsetLeft;
        this.warningInsetRight = warningInsetRight;
        this.layerDrawable.setLayerInset(0, dpToPx(warningInsetLeft), dpToPx(warningInsetUp), dpToPx(warningInsetRight), dpToPx(warningInsetBottom));
        return this;
    }

    public Noty hasShadow(boolean hasShadow){
        this.hasShadow = hasShadow;
        if(!hasShadow){
            this.shadowRadius = 0;
            setWarningBoxShadow(this.shadowRadius, this.shadowOffsetX, this.shadowOffsetY, this.shadowColor);
        }
        return this;
    }

    public Noty setWarningBoxPosition(WarningPos position){
        this.rlp.addRule(getWarningPos(this.warningBoxPosition), 0);
        this.rlp.addRule(getWarningPos(position));
        this.rlp.addRule(RelativeLayout.CENTER_HORIZONTAL);
        this.warningBoxPosition = position;
        return this;
    }

    private int getWarningPos(WarningPos position){
        if(position == WarningPos.TOP) return RelativeLayout.ALIGN_PARENT_TOP;
        else if(position == WarningPos.BOTTOM) return RelativeLayout.ALIGN_PARENT_BOTTOM;
        else if(position == WarningPos.CENTER) return RelativeLayout.CENTER_VERTICAL;
        else return RelativeLayout.ALIGN_PARENT_TOP;
    }

    public Noty setWarningBoxPaddings(int left, int top, int right, int bottom){
        int l = dpToPx(left);
        int r = dpToPx(right);
        int u = dpToPx(top);
        int d = dpToPx(bottom);
        this.contentFramePaddingLeft = left;
        this.contentFramePaddingUp = top;
        this.contentFramePaddingRight = right;
        this.contentFramePaddingDown = bottom;
        this.contentFrame.setPadding(l, u, r, d);
        return this;
    }

    public Noty setWarningBoxMargins(int left, int top, int right, int bottom){
        int l = dpToPx(left);
        int r = dpToPx(right);
        int u = dpToPx(top);
        int d = dpToPx(bottom);
        this.warningMarginLeft = left;
        this.warningMarginTop = top;
        this.warningMarginRight = right;
        this.warningMarginBottom = bottom;
        this.rlp.setMargins(l, u, r, d);
        return this;
    }

    // ===================== \\
    //    Warning TextView   \\
    // ===================== \\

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