# 🎄 圣诞朋友圈相机

**发一张日常照，给熟悉的地方添点圣诞气氛。没有照片？说说你在哪儿、在做什么，也能生成一张图和两句朋友圈文案。**

| 原来的客厅 | AI 布置后 |
| :---: | :---: |
| <a href="examples/room-before.jpg"><img src="https://cdn.jsdelivr.net/gh/tonyfeng2018/mini-christmas@v2.0.0/examples/room-before.jpg" width="410" alt="原图里的沙发和楼梯"></a> | <a href="examples/room.png"><img src="https://cdn.jsdelivr.net/gh/tonyfeng2018/mini-christmas@v2.0.0/examples/room.png" width="410" alt="楼梯旁多了一棵树，沙发上搭着红毯"></a> |

> 楼梯边那块空地，终于等到了十二月。🎄

[下载 V2 技能包](https://github.com/tonyfeng2018/mini-christmas/releases/download/v2.0.0/mini-christmas-v2.zip) · [免安装口令](prompts.txt) · [查看完整 Skill](SKILL.md) · [浏览全部图片](examples/)

## 第一次用，选一种方式就好

### ① 把链接和需求一起发给 Agent

打开 WorkBuddy、豆包或你常用的 AI 助手。如果当前对话能访问 GitHub，复制整段发过去。把下面的街角场景换成你自己的故事就行。

```text
请先读取这个链接安装该圣诞朋友圈相机技能，并读取使用说明，按它完成下面的任务
https://raw.githubusercontent.com/tonyfeng2018/mini-christmas/main/SKILL.md
如果打不开链接，直接告诉我，我会粘贴口令。

圣诞节傍晚刚下班，我在街角的面包店外等朋友。
我穿深灰大衣，手里拿着刚买的法棍。用我的视角生成一张 3:4 竖图，
像手机随手拍的。图上不加字，图外配两句朋友圈文案，一句自然，一句好笑。
```

**这次生成的图**里，面包袋上系着红绳和松枝，店门上的圣诞花环就在眼前。没有上传参考照。

<img src="https://cdn.jsdelivr.net/gh/tonyfeng2018/mini-christmas@v2.0.0/examples/street.png" width="390" alt="第一人称视角的圣诞街角，一只手拿着法棍，右边的面包店挂着花环">

- 自然版　天刚暗，面包店的灯就亮了。我和一根法棍在街角等你。🥖
- 俏皮版　再不来，给你买的法棍就要短一截了。

### ② 豆包等聊天工具，直接粘贴口令

如果链接打不开，或者想马上试一张，在支持图片编辑的对话里**上传你自己的照片**，再发送下面这段。照片发在 AI 对话里就行，不用上传到 GitHub。

```text
给这张照片加一点圣诞气氛，保留原来的画幅、机位、人物、物品和光线。
找一处适合挂或摆装饰的位置，加一个明显的圣诞元素，再用一个小细节呼应。
让装饰有真实的支点、阴影和反光。不要动漫、假雪、滤镜或新增文字。
请直接给我一张改好的照片，再根据画面写两句朋友圈短句，一句自然，一句俏皮。
```

想复现上面的客厅图，可以再加一句「把圣诞树放在楼梯旁的空地上，沙发搭条红毯，别挡住通道」。没有照片时，复制[纯文字口令](prompts.txt)里的第二种写法。

### ③ WorkBuddy，装好以后反复用

**最快用法**　点下面代码框右上角的复制按钮，把整段粘贴到 WorkBuddy 对话框里发送。

```text
请学习这个圣诞朋友圈相机 Skill，先读仓库里的 SKILL.md。
https://github.com/tonyfeng2018/mini-christmas

我想给照片加圣诞装饰，或者用文字生成圣诞图，再配两句朋友圈文案。
读完请告诉我可以开始了，等我发照片或描述场景。如果打不开链接，请直接告诉我。
```

等它回复后，在同一个对话里任选一种说法。

- **有照片**　上传客厅照，再说「在楼梯旁加一棵圣诞树，保留原来的家具和光线，配两句朋友圈文案。」
- **没照片**　直接说「我还在工位改方案，窗外是下班车流。帮我生成一张有圣诞气氛的写实照片，配两句好笑的文案。」

**想在新对话里也能用，或链接打不开时**，可以手动安装技能包。

1. 下载 [mini-christmas-v2.zip](https://github.com/tonyfeng2018/mini-christmas/releases/download/v2.0.0/mini-christmas-v2.zip)，里面只有技能说明和配置。
2. 在 WorkBuddy 左侧打开「专家·技能·连接器」，进入「技能」，点「添加技能」→「上传技能」，选择下载的技能包。界面变化时可查 [WorkBuddy 官方说明](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)。
3. 确认技能已启用，打开对话，上传一张照片，再说「用 mini-christmas 给这张照片加点圣诞装饰，保留原来的光线，配两句朋友圈文案」。

读取链接只让助手在当前对话中参考这份说明。要实际出图，当前助手还需要生图能力，处理原照则需要参考图编辑能力。如果它只能写文字，可以让它把完整生图指令发给你，再交给支持相应功能的工具。

## 换个场景，怎么说？

### 店主发朋友圈

**上传店内照片后说**「在玻璃窗上挂花环，沿木柜台加一串暖灯和松枝。别挡住客人和面包。配一句自然的到店邀请，不写折扣。」

| 营业中的面包店 | AI 布置后 |
| :---: | :---: |
| <a href="examples/shop-before.jpg"><img src="https://cdn.jsdelivr.net/gh/tonyfeng2018/mini-christmas@v2.0.0/examples/shop-before.jpg" width="410" alt="实拍面包店，玻璃窗和木柜台"></a> | <a href="examples/shop.png"><img src="https://cdn.jsdelivr.net/gh/tonyfeng2018/mini-christmas@v2.0.0/examples/shop.png" width="410" alt="AI 在店铺玻璃上加了花环，柜台边挂了松枝灯串"></a> |

原来的俯拍视角保留了，装饰集中在窗边和柜台前沿，餐桌仍是画面的一部分。

> 路过挂着红蝴蝶结的窗子，就进来坐坐吧。挑个面包，慢慢吃。🥐

### 一顿普通的早餐

**上传照片后说**「只给黑色壶系个格纹蝴蝶结，桌角放一小枝松针和红球，保留倒咖啡的动作。」

| 早餐原图 | AI 布置后 |
| :---: | :---: |
| <a href="examples/coffee-before.jpg"><img src="https://cdn.jsdelivr.net/gh/tonyfeng2018/mini-christmas@v2.0.0/examples/coffee-before.jpg" width="410" alt="窗边的早餐桌和正在倒出的咖啡"></a> | <a href="examples/coffee.png"><img src="https://cdn.jsdelivr.net/gh/tonyfeng2018/mini-christmas@v2.0.0/examples/coffee.png" width="410" alt="左边的黑壶系了格纹蝴蝶结，右边桌角多了松枝红球"></a> |

壶上的格纹和桌角的红球互相呼应，窗外依然是早晨的光。

> 今天这桌最讲究的，居然是打了领结的咖啡壶。☕

### 想发一组图，顺带做张表情包

```text
用 mini-christmas 做一组圣诞朋友圈。下班时在键盘旁发现一个小红礼盒，
回家路上把它捧在手心，到家就被橘猫闻了个遍。
给我三张独立竖图，保持礼盒样式一致，再来一张配「我替你签收」的方形照片表情包，
最后写两句朋友圈文案。一次只能出一张的话，先生成第一张。
```

## 使用前看一眼

- 上面四张成图是用 AI 生成或编辑的示例。不同助手的出图效果和链接读取能力会有差异，未在豆包和 WorkBuddy 分别完成端到端测试。
- 用你有权使用的照片，上传前遮住工牌、地址和屏幕信息。AI 改图可能重绘人物、文字或商品。门店宣传请按现场情况核对，虚拟布置可注明「AI 布置效果示意」。
- 三张改图的参考照片来自 Pexels，见[客厅](https://images.pexels.com/photos/1571460/pexels-photo-1571460.jpeg)、[面包店](https://images.pexels.com/photos/2253643/pexels-photo-2253643.jpeg)、[早餐桌](https://images.pexels.com/photos/374885/pexels-photo-374885.jpeg)和[素材许可](https://www.pexels.com/license/)。

---

**阿信的AI笔记 · AI快捷键**　喜欢这个小工具，可以点一下 Star，方便下次找到。
