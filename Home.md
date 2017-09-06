Welcome to the FFToolModule wiki!
# 1,xib协议

专门用来加载xib 的通用协议 FFLoadXibProtocol 

使用：

  遵守 ‘FFLoadXibProtocol’协议
 
如：
 class HomePageInLoginBottomView: UIView,FFLoadXibProtocol {
  }

  let view = HomePageInLoginBottomView.ff_LoadXib()
# 2,本地通知

FFLocalNotification_Plugin
使用：
FFLocalNotification_PluginaddNotification(“测试")
# 3,错误弹框

 showWrongActivity
 使用：
 self.showWrongActivity("错误", isHide: true)