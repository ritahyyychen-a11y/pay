app_string.dart  
/// 存钱剧情 App 全局所有文案常量  
/// 适配：首页、创建荷包、个人主线剧情、多人支线剧情、规则、升华文案  
/// 可直接全局引用，无需二次修改  
class AppString {  
// ====================== 首页通用文案 ======================  
static const String homeTitle = "我的小荷包";  
static const String homeSubTitle = "专款专用，花哪笔用哪笔";  
static const String createNewPocket = "创建新荷包";  
static const String seeAllPocket = "查看全部荷包";  
static const String pocketDataTip = "余额、累计存入、本月支出";  
// ====================== 创建荷包页面文案 ======================  
// 荷包类型标题  
static const String personalPocketTitle = "个人专款荷包";  
static const String sharePocketTitle = "多人共享荷包";  
// 个人专款荷包标签  
static personalPocketList = [  
"旅行基金",  
"换新手机",  
"房租备用金",  
"奶茶基金"  
];  
// 多人共享荷包标签  
 sharePocketList = [  
"情侣共同开销",  
"家庭生活费",  
"室友合租分摊",  
"班级班费"  
];  
// 荷包设置项  
static const String pocketName = "荷包名称";  
static const String targetMoney = "目标金额";  
static const String autoSaveTitle = "自动攒钱";  
static const String autoSaveDay = "每日自动存";  
static const String autoSaveWeek = "每周自动存";  
static const String autoSaveMonth = "每月自动存";  
static const String consumeLimit = "消费限额：每月最多花";  
static const String createSuccessUnlockStory = "完成创建 → 解锁第一章剧情";  
// ====================== 个人主线剧情文案 ======================  
// 第一章：从零开始的存钱计划  
static const String storyChapter1Content =  
"你刚工作不久，总忍不住乱花钱，工资一到账很快见底。\n"  
"你想为毕业旅行存一笔钱，却总是坚持不下来。\n"  
"今天，你创建了第一个小荷包：旅行基金。\n"  
"系统自动帮你开启每日自动存 20 元。\n"  
"第一笔钱存入，荷包亮起：你的第一笔存款已到账。";  
static const String storyChapter1Btn1 = "继续自动攒钱";  
static const String storyChapter1Btn2 = "手动多存一笔";  
static const String storyChapter1Btn3 = "暂停自动攒钱";  
// 第二章：克制诱惑・守住荷包  
static const String storyChapter2Content =  
"发工资第二天，朋友约你逛街买鞋、聚餐、喝奶茶。\n"  
"你打开支付界面，看到：\n\n"  
"可用余额：旅行荷包 380 元 \n"  
"本月剩余额度：620 元 \n\n"  
"系统弹出提示：这笔消费将从「旅行荷包」扣除，是否继续？";  
// 第二章分支剧情  
static const String storyChapter2Choose1Title = "坚持不花";  
static const String storyChapter2Choose1Content =  
"你忍住了消费，荷包金额保持不变。\n"  
"你离旅行又近了一步，自律会给你回报。";  
static const String storyChapter2Choose2Title = "小额消费";  
static const String storyChapter2Choose2Content =  
"扣 50 元，余额减少。\n"  
"偶尔放松可以，别超预算就好。";  
static const String storyChapter2Choose3Title = "大额消费";  
static const String storyChapter2Choose3Content =  
"扣 500 元，额度变红。\n"  
"这个月预算快用完了，接下来要省着点。";  
// 第三章：习惯养成・看见成长  
static const String storyChapter3Content =  
"坚持 30 天，你的旅行荷包已经存下：1680 元。\n"  
"系统生成账单：\n\n"  
"本月存入：680 元 \n"  
"自动攒笔数：30 笔 \n"  
"克制消费次数：7 次 \n\n"  
"解锁剧情：你已经不再是月光族，小荷包帮你守住了钱。";  
// 第四章：目标达成・圆满结局  
static const String storyChapter4Content =  
"第 250 天，旅行荷包存入：5020 元。\n"  
"目标达成！\n\n"  
"系统动画：荷包炸开，弹出勋章：旅行达成 \n\n"  
"你用自己存下的钱，完成了一场说走就走的旅行。\n"  
"每一笔自动存入，都在为你的梦想铺路。";  
static const String medalTravelSuccess = "旅行达成";  
// ====================== 多人共享支线剧情（情侣通用模板） ======================  
static const String shareStoryCoupleStart =  
"你和伴侣想一起存钱，避免花钱不同步、事后算账麻烦。\n"  
"你们共同创建：情侣生活荷包 \n\n"  
"双方都可存钱 \n"  
"共同消费直接扣荷包 \n"  
"账单互相可见";  
static const String shareStoryCoupleProcess =  
"发工资，两人各存 500 元 → 荷包 + 1000\n"  
"超市买菜、外卖、电影票 → 直接扣荷包 \n"  
"账单自动记录：谁存的、花在哪、一目了然";  
static const String shareStoryCoupleClimax =  
"月底打开账单：\n\n"  
"本月共同存入：2600 元 \n"  
"共同支出：1800 元 \n"  
"剩余：800 元 \n\n"  
"不用再扯皮谁垫付、谁花多，小荷包让感情更轻松。";  
static const String shareStoryCoupleEnd =  
"你们用剩余的钱，一起吃了顿庆祝餐。\n"  
"共同存钱，让生活更有安全感。";  
// ====================== 产品核心规则文案 ======================  
static const String rule1 = "专款专用：一个荷包一个用途，不混用、不乱花";  
static const String rule2 = "自动攒钱：每天 / 每周 / 每月自动存入，强制存钱";  
static const String rule3 = "支付即扣荷包：付款时直接选荷包，不用转账";  
static const String rule4 = "账单透明：每一笔存入、支出都可查";  
static const String rule5 = "目标激励：存到目标金额，解锁结局剧情";  
static const String rule6 = "多人共享：情侣、家人、室友共用，共管钱不吵架";  
// ====================== 主题升华收尾文案 ======================  
static const String endingSlogan1 = "小荷包不是限制消费，是帮你守住想存的钱。";  
static const String endingSlogan2 = "自动存钱 = 不用靠毅力，靠机制养成习惯。";  
static const String endingSlogan3 = "共享荷包 = 不用算账，关系更舒服。";  
static const String endingSlogan4 = "每一笔存入，都是为自己的未来多一份底气。";  
}  
