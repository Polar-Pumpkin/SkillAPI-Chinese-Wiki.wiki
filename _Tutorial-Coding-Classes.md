## 第 1 步 - 继承 RPGClass 类
若要开始创造您自己的职业, 您需要创建一个继承了 RPGClass 类的 Java 类. 这是一个由 SkillAPI 提供的职业类的模板. 类的声明应该看起来是这个样子的:

```java
public class MyClass1 extends RPGClass
```

## 第 2 步 - 类构造器
RPGClass 提供了三种不同的类构造器供您选择. 该使用哪一种取决于您想要创建的职业的类型. 三个选项分别为:

```java
// 该构造器适用于创建一个最基础的职业, 位于默认的职业分组中 (即 "class" 分组). 
// 这是最简单的起步方式, 并且适用于您服务器所需要的的基础职业.
//
// 参数 "name" 即该职业的名字. 将被用于作为该职业的 ID 保存至配置文件,
// 以及当玩家需要加入该职业时, 在命令中所需要输入的内容.
//
// 参数 "icon" 是该职业在菜单中的显示图标, 
// 为一位玩家在其转职路线中选择技能树的时候的界面. 
// 对于当下来讲, 除非您使用了多职业组, 否则这东西还用不到, 
// 但是在未来可能会有大用处.
//
// 参数 "maxLevel" 是该职业可以达到的最大等级. 
// 若该职业是转职路线中的一部分,
// 那么该等级也是允许玩家转职入下一职业所需的条件.
RPGClass(String name, ItemStack icon, int maxLevel);

// 该构造器用于为您在默认职业组中的基础职业创建转职路线.
// 参数 "parent" 即该职业在转职路线中的上位职业.
// 举个例子, 如果您希望 "打手(Fighter)"可以转职为 
// "战士(Warrior)", 那么您就需要在 "战士(Warrior)" 职业类的构造器, 
// 即该构造器中, 设置该参数为 "打手(Fighter)".
RPGClass(String name, ItemStack icon, int maxLevel, String parent);

// 该构造器与上一个相同, 除了该构造器允许您指定职业组.
//
// 职业组用于创建一个新的职业分支, 
// 玩家可以在发展普通职业的同时发展该分支中的职业.
// 举个例子, 您可以创建一个 "种族(race)" 职业分支,
// 若您在常规职业分支(即默认职业组)和 "种族(race)" 分支中都至少创建了一个职业于其中,
// 玩家便可以同时加入于两个分支中各加入一个职业游玩.
RPGClass(String name, ItemStack icon, int maxLevel, String group, String parent);
```

## 第 3 步 - 设置生命值与法力值
下一步您需要设置该职业的基础生命值和法力值. 您可以控制职业伊始拥有多少生命/法力值与每次升级可以提升多少生命/法力值. 若想这么做, 您需要在构造器中写入以下代码:

```java
// 设置职业的生命值. 
// 第一个数字为职业 1 级时的生命值. 
// 第二个数字为每次升级时获得的生命值. 
settings.set(ClassAttribute.HEALTH, 25, 0.75);

// 设置职业的法力值. 
// 第一个数字为职业 1 级时的法力值. 
// 第二个数字为每次升级时获得的法力值. 
settings.set(ClassAttribute.MANA, 15, 0.25);
```

## 第 4 步 - 添加技能
职业当然需要通用/其专属的技能, 并且添加它们也非常的简单. 该部分内容需要和生命值与法力值一样, 在构造器中完成配置. 添加技能的代码如下:

```java
// 为职业添加技能. 
// 您可以在方法中输入任意数量您想要添加的技能. 
// 任何无效的技能名将会在运行插件时自动从列表中剔除.
addSkills(
    "MySkill1",
    "MySkill2",
    "MySkill3"
);
```

## 第 5 步 - 其他内容 
以下内容不是必须的, 但是它们可以帮助您更加深入地自定义您的职业. 以下是所有可用的选项:

```java
// 设置职业的前缀称号. 可以简单到只是带了颜色的职业名.
// 将用于作为职业的聊天前缀, 计分板的标题, 以及职业的显示名, 位于职业 ID 后方.
// 如果这些功能都在配置文件中禁用了, 那该前缀啥用处也没有.
setPrefix(String prefix);

// 职业中法力的显示名. 这仅会在当玩家的法力值低下的时候用于计分板中的统计信息或提示信息中.
// 该配置项可用于给予特殊的职业特殊的法力名,
// 例如狂战士(berserker)的 "怒气(Rage)", 抑或是工程师(engineer)的 "能量(Energy)" . 
setManaName(String name);

// 该配置项可决定该职业于每一个间隔时间后可回复多少法力值.
// 默认情况下, 每秒恢复一次, 但是配置文件中 "Mana" 配置项下的 "freq" 子配置项,
// 可让您控制该间隔时间更长或更短一些.
setManaRegen(double amount);

// 该配置项可让您决定该职业可从何处获取职业经验.
// 默认情况下, 可从怪物, 任务, 以及命令中获取职业经验.
setAllowedExpSources(ExpSource ... sources);

// 与上一个方法类似, 但是该方法只是向允许项列表中添加一个新的项目,
// 而不是一次覆盖掉原先存在的项目.
allowExpSource(ExpSource source);

// 与上一个方法类似, 只是该方法从列表中删除一个允许项, 而不是添加.
disallowExpSource(ExpSource source);
```

## 第 6 步 - 事件监听 
若您需要在您的职业中监听事件, 只需要实现 Bukkit 的监听器(Listener)类接口, 然后 SkillAPI 将会自动处理并注册您的监听器(EventHandler).

### 示例职业
这是一个使用了所有可用特性的代码职业示例:
```java
import com.sucy.skill.api.classes.ClassAttribute;
import com.sucy.skill.api.classes.RPGClass;
import com.sucy.skill.api.enums.ExpSource;
import org.bukkit.ChatColor;
import org.bukkit.Material;
import org.bukkit.inventory.ItemStack;
import org.bukkit.inventory.meta.ItemMeta;

import java.util.ArrayList;

public class Alchemist extends RPGClass {
    
    // 您也可以使用描述性文字来设置图标
    private static final ItemStack ICON = new ItemStack(Material.POTION) {{
        ItemMeta meta = ICON.getItemMeta();
        meta.setDisplayName(ChatColor.GOLD + "Alchemist");
        meta.setLore(new ArrayList() {{
            add("");
            add(ChatColor.GRAY + "A hybrid between offense");
            add(ChatColor.GRAY + "and support, the alchemist");
            add(ChatColor.GRAY + "uses potions to apply AOE");
            add(ChatColor.GRAY + "debilitation and healing.");
        }});
        setItemMeta(meta);
    }};

    public Alchemist() {
        super("Alchemist", ICON, 40);

        settings.set(ClassAttribute.HEALTH, 25.375, 0.375);
        settings.set(ClassAttribute.MANA, 100, 0);

        setPrefix(ChatColor.GOLD + "Alchemist");
        setManaName("Alchemy");
        setManaRegen(2);
        setAllowedExpSources(ExpSource.MOB, ExpSource.QUEST, ExpSource.COMMAND);

        addSkills(
                "Explosion Potion",
                "Flash Bang",
                "Gooey Adhesive",
                "Health Potion",
                "Potion of Sickness",
                "Immunity"
        );
    }
}
```