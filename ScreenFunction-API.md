ScreenFunction dll现在提供以下几个API
1. GetWindowImg ： 获取窗口的HBITMAP
1.1 形式
HBITMAP GetWindowImg（
                     _in_ HWND hWnd
                    ）;
1.2 传递参数
  _in_ HWND hWnd 为窗口的句柄，可以为FindWindow所获得的窗口句柄等等
1.3 返回值
  _out_ HBITMAP hBmp 为当前窗口所显示在屏幕上的信息，或者说对程序窗口进行了截图，可供其他程序调用。
2. GetWindowMultiPixel : 获取程序内特定位置的像素信息。
2.1 形式
int GetWindowMultiPixel(
                        _in_ HWND hWnd,
                        _in_ int x,
                        _in_ int y
                       );
2.2 传递参数

***

***
