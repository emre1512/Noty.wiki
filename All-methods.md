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

    public Noty tapToDismiss(boolean tapToDismiss){
        this.tapToDismiss = tapToDismiss;
        return this;
    }

    public Noty setAnimation(RevealAnim reveal, DismissAnim dismiss, int revealTime, int dismissTime){
        this.revealTime = revealTime;
        this.dismissTime = dismissTime;

        if(reveal == RevealAnim.SLIDE_UP){
            revealAnimation = new TranslateAnimation(0,0,this.screenHeight,0);
        }
        else if(reveal == RevealAnim.SLIDE_DOWN){
            revealAnimation = new TranslateAnimation(0,0,-this.screenHeight,0);
        }
        else if(reveal == RevealAnim.FADE_IN){
            revealAnimation = new AnimationUtils().loadAnimation(context, android.R.anim.fade_in);
        }
        else if(reveal == RevealAnim.NO_ANIM){
            revealAnimation = new TranslateAnimation(0,0,0,0);
            this.revealTime = 0;
        }

        if(dismiss == DismissAnim.BACK_TO_BOTTOM){
            dismissAnimation = new TranslateAnimation(0,0,0,this.screenHeight);
        }
        else if(dismiss == DismissAnim.BACK_TO_TOP){
            dismissAnimation = new TranslateAnimation(0,0,0,-this.screenHeight);
        }
        else if(dismiss == DismissAnim.FADE_OUT){
            dismissAnimation = new AnimationUtils().loadAnimation(context, android.R.anim.fade_out);
        }
        else if(dismiss == DismissAnim.NO_ANIM){
            dismissAnimation = new TranslateAnimation(0,0,0,0);
            this.dismissTime = 0;
        }

        return this;
    }

    private void createShape(){
        this.shapeDrawable = new ShapeDrawable();
        this.layerDrawable = new LayerDrawable(new Drawable[] { shapeDrawable });
    }

    private void createWarning(String color,boolean isToggle){
        setWarningBoxRadius(this.topLeftRadius, this.topRightRadius, this.bottomLeftRadius, this.bottomRightRadius);
        if(isToggle){
            toggleWarningbgColor(color);
        }else{
            setWarningBoxBgColor(color);
        }
        setWarningBoxShadow(this.shadowRadius, this.shadowOffsetX, this.shadowOffsetY, this.shadowColor);
        shapeDrawable.getPaint().setAntiAlias(true);
        shapeDrawable.getPaint().setStyle(Paint.Style.FILL);
        setWarningInset(this.warningInsetLeft, this.warningInsetUp, this.warningInsetRight, this.warningInsetBottom);
    }

    public Noty setWarningBoxRadius(float topLeftRadius, float topRightRadius,
                                    float bottomLeftRadius, float bottomRightRadius){
        int topLeft = dpToPx(topLeftRadius);
        int topRight = dpToPx(topRightRadius);
        int bottomLeft = dpToPx(bottomLeftRadius);
        int bottomRight = dpToPx(bottomRightRadius);

        this.topLeftRadius = topLeftRadius;
        this.topRightRadius = topRightRadius;
        this.bottomLeftRadius = bottomLeftRadius;
        this.bottomRightRadius = bottomRightRadius;

        this.shapeDrawable.setShape(new RoundRectShape(new float[] {topLeft, topLeft, topRight, topRight,
                bottomLeft, bottomLeft, bottomRight, bottomRight }, null, null));

        return this;
    }

    public Noty setShadowColor(String htmlColor){
        this.shadowColor = htmlColor;
        this.shapeDrawable.getPaint().setShadowLayer(this.shadowRadius, this.shadowOffsetX, this.shadowOffsetY, Color.parseColor(htmlColor));
        return this;
    }

    public Noty setWarningBoxBgColor(String htmlColor){
        //this.tappedColor = htmlColor;
        this.warningBoxBgColor = htmlColor;
        this.shapeDrawable.getPaint().setColor(Color.parseColor(htmlColor));
        return this;
    }

    private void toggleWarningbgColor(String htmlColor){
        this.shapeDrawable.getPaint().setColor(Color.parseColor(htmlColor));
    }

    public Noty setWarningTappedColor(String htmlColor){
        this.tappedColor = htmlColor;
        return this;
    }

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