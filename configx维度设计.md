### Configx配置的维度包括
* 应用
* 环境
* Profile

### 应用维度
应用维度是配置的基本维度。

### 环境维度
环境维度为了区分应用下的不同环境的配置，例如dev、test、prod分别代表本地、测试、线上环境。
不同环境之前的配置完全隔离。

### Profile维度
对于一个简单的项目，应用维度、环境维度就够用了。
但是对于复杂的项目，比如以下这个游戏：
游戏是一款SLG游戏，IOS平台和Android平台两个平台独立运营，并且每个平台下都分服，假如IOS开了10个服，Android开了10个服。
由于IOS和Android平台独立运营，如果只有应用维度、环境维度，我们就必须将这两个平台的配置分别放到不同的环境下，比如ios-prod、android-prod，并且这两个环境下的大部分配置文件都是共用的，只有少部分文件是差异化的比如活动配置文件[activity.xml]，这样就导致更改公共的哪些配置文件时，需要同时修改两个环境下的配置文件，给配置文件的维护带来了很多的不便。

为此，我们引入了Profile维度，用来解决两个环境之间的配置继承。

那么Profile是如何解决环境之间的配置继承的呢？

首先Profile这个维度是跟环境维度平行的，并不是环境的子维度，每个环境下的配置可以指定所属的Profile，原来每个环境下的配置是不能重复的，增加了Profile维度之后，环境下的一个配置可以在每个Profile下各有一份。

比如prod环境下的activity.xml配置，假如有3个Profile分别为default、ios、android。
那么prod环境下的activity.xml可以定义3个配置，分别属于3个Profile，即default、ios、android。

如图：
创建了3个环境：
![3个环境](https://github.com/zouzhirong/configx/blob/master/docs/images/env.png)

创建了3个Profile：
![3个profile](https://github.com/zouzhirong/configx/blob/master/docs/images/profile.png)

在prod环境下，创建了3个activity.xml，分别属于default、ios、android 3个不同的Profile。
![活动](https://github.com/zouzhirong/configx/blob/master/docs/images/activity.png)

client来配置时，需要同时指定这三个维度：
* 应用，指定获取哪个应用下的配置
* 环境，指定获取哪个环境下的配置
* Profiles，指定获取哪些Profile下的配置，可以指定多个Profile，指定的顺序代表了Profile的优先级，前面的Profile的配置会覆盖后面的Profile的配置。

那么上面的例子，我们可以这样指定：
* 应用，指定demo应用的ID
* 环境，指定为prod
* profiles，IOS平台指定为ios,defualt，Android平台指定为android,default，这里default可以省略，IOS平台指定为ios，Android平台指定为android。

对于IOS平台，由于prifiles为ios[,default]，那么会获取ios和default两个profile下的配置，如果两个profile下有相同的配置，比如activity.xml，那么会使用ios下的activity.xml，因为它的优先级更高，而其他配置由于在ios下没有定义，都在默认的profile下定义的，只要看起来就像ios继承了默认profile下的配置，只是覆盖了默认profile下的activity.xml这个配置而已。

对于Android平台，由于prifiles为android[,default]，那么会获取android和default两个profile下的配置，如果两个profile下有相同的配置，比如activity.xml，那么会使用android下的activity.xml，因为它的优先级更高，而其他配置由于在android下没有定义，都在默认的profile下定义的，只要看起来就像android继承了默认profile下的配置，只是覆盖了默认profile下的activity.xml这个配置而已。

profiles不仅可以支持2个，可以指定若干个。
比如现在这个游戏要求新开的10服的活动配置[activity.xml]与其他9个服不同，这样的话，我们可以分别为ios平台和android平台增加2个新的profile分别为：ios-server-10、android-server-10，然后在ios-server-10、android-server-10下分别定义activity.xml，然后客户端获取配置时指定profiles。
![profiles](https://github.com/zouzhirong/configx/blob/master/docs/images/profile-activity.png)
![activity2](https://github.com/zouzhirong/configx/blob/master/docs/images/activity2.png)


ios平台的每个服的profiles指定为：ios-server-服ID,ios，这样10服由于定义了activity.xml，就能优先获取到ios-server-10下的activity.xml。
android平台的每个服profiles指定为：android-server-服ID,ios，这样10服由于定义了activity.xml，就能优先获取到ios-server-10下的activity.xml。


