## 第 1 步 - 依赖 SkillAPI
第一件事情就是您应该为您的项目添加 SkillAPI 依赖. 这并不需要一个专门的 .jar 文件, 只需要从 BukkitDev 页面下载一个最新版的 .jar 或您服务器上使用的版本. 若您不知道如何在您的编辑器中添加一个 .jar 文件的依赖, 请在使用该 API 开发附属插件前查阅基础教程或部署好开发环境.

## 第 2 步 - plugin.yml
在您的附属插件的 plugin.yml, 您需要设置 SkillAPI 为其依赖(depend)或软依赖(softdepend), 取决于您需要 SkillAPI 在您的插件中做什么. 大多数情况下, 您需要将其设置为依赖, 因为没有 SkillAPI 您的插件就无法正常工作.

```java
depend: [SkillAPI]
```

## 第 3 步 - 实现 SkillPlugin 接口
假设您想用 API 创造您自己的代码技能或代码职业, 您需要在您插件的主类中实现 SkillPlugin 接口. 类声明应该看起来是这个样子的:
```java
public class MyPlugin extends JavaPlugin implements SkillPlugin
```
该接口可以在 SkillAPI 注册技能和职业时告知其您的插件中的自定义技能/职业. 现在您需要做的就是实现接口中的方法. 它们是:
```java
public void registerSkills(SkillAPI api) { }
public void registerClasses(SkillAPI api) { }
```
这两个方法会给予 SkillAPI 您的自定义技能/职业对象. 您必须且只能在 registerSkills 方法中注册技能, 在 registerClasses 方法中注册职业. 添加其他的任何内容都没有用. 若需要添加技能或职业, 您将需要通过方法参数给予您的 API 实例中的两个方法之一:
```java
// 添加单个技能
api.addSkill(new MySkill1());

// 一次添加多个技能
// 您可以在方法中填入任意数量您想添加的技能
api.addSkills(
    new MySkill2(),
    new MySkill3(),
    new MySkill4()
);

// 添加单个职业
api.addClass(new MyClass1());

// 一次添加多个职业
// 您可以在方法中填入任意数量您想添加的职业
api.addClasses(
    new MyClass2(),
    new MyClass3(),
    new MyClass4()
);
```
## 第 4 步 - 提供动态元件
若您开发了自定义动态元件, 您也可以通过实现以下方法来使 SkillAPI 加载它们:
```java
List<Trigger> getTriggers();
List<CustomEffectComponent> getComponents();
```
当您实现该方法时, 仅需要提供一个您所创建的触发器(triggers)/元件(components)的列表, 然后 SkillAPI 将负责其余的工作.
## 第 5 步 - 测试! 
当您完成了您自定义代码技能/职业的开发, 并将其添加到了 API 中, 您已经准备好测试它们了! 编译您的插件然后试一试.

### Example
这是一个示例插件的实现:
```java
import com.sucy.skill.SkillAPI;
import com.sucy.skill.api.SkillPlugin;
import org.bukkit.plugin.java.JavaPlugin;

public class ExamplePlugin extends JavaPlugin implements SkillPlugin {

    @Override
    public void registerSkills(SkillAPI skillAPI) {

        skillAPI.addSkills(
                new ExplosionPotion(),
                new FlashBang(),
                new GooeyAdhesive(),
                new HealthPotion(),
                new PotionOfSickness(),
                new Immunity()
        );
    }

    @Override
    public void registerClasses(SkillAPI skillAPI) {
        skillAPI.addClasses(
                new Alchemist()
        );
    }
    
    @Override
    public List<Trigger> getTriggers() {
        return ImmutableList.of(
                new CustomSkillDealtTrigger()
        );
    }
    
    @Override
    public List<CustomEffectComponent> getComponents() {
        return ImmutableList.of(
            new CustomExplosionMechanic(),
            new CustomChanceCondition()    
        );
    }
}
```