
This is a simple control that allows see the bottom view by sliding the upper view pressing the button. Double tap on the button unfold (or folds) the upper view.

## Screenshots
![](https://github.com/JaCaLla/DropdownViewDemo/blob/6d0035df2ffa2b00b78b81bf98128dd9b57cf5c3/DropdownViewDemo/Screenshots/IMG_3004.PNG)

![](https://github.com/JaCaLla/DropdownViewDemo/blob/6d0035df2ffa2b00b78b81bf98128dd9b57cf5c3/DropdownViewDemo/Screenshots/IMG_3005.PNG)
![](https://github.com/JaCaLla/DropdownViewDemo/blob/6d0035df2ffa2b00b78b81bf98128dd9b57cf5c3/DropdownViewDemo/Screenshots/IMG_3006.PNG)

## Getting started
Just extend your viewController from JCDropDownViewController and setup your view controller in the following way

> @interface ViewController(){
    
    __weak IBOutlet UIView *svwUpper;
    __weak IBOutlet UIButton *btnDropDownbutton;
}

@end


@implementation ViewController



- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view, typically from a nib.
    
    [super setUpperView:svwUpper button:btnDropDownbutton];
    
}