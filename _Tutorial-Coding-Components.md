## 第 1 步 - 继承 CustomEffectComponent 类
一切的开始, 起源于一个继承了 CustomEffectComponent 类的 Java 类. 这是一个由 SkillAPI 提供的模板, 已经定义了作为一个动态组件的所有所需方法.
```java
public class MyMechanic extends CustomEffectComponent
```
## 第 2 步 - 实现方法
现在您需要实现这个接口, 需要添加所有所需的方法. 你的 IDE 也许会为您自动生成这些方法. 所需的方法有:
```java
/**
 * @return 您的组件的唯一 ID (在技能的 .yml 文件中会用到)
 */
String getKey();

/**
 * 您应该在这三种类型中选其一. 尽管这主要是针对分组的, 实际上对于机制, 也有细微的行为差别.
 *   CONDITION - 该组件用于检查目标是否满足一定条件
 *   MECHANIC - 该组件对特定目标(群)执行一定动作
 *   TARGET - 该组件用于选定新的目标
 *
 * Mechanic(机制)是唯一的默认不允许存在子组件的类型. 若要覆写此设定,
 * 请实现 {@link CustomComponent#isContainer()} 方法.
 *
 * @return 动态组件的类型, 用于描述该组件的一般用途
 * @see ComponentType
 */
ComponentType getType();

/**
 * @return 展示在编辑器中的该组件的描述内容
 */
String getDescription();

/**
 * 定义在编辑器中所有用户可配置的设置选项.
 * 您可以使用以下任意一种设置选项类型:
 *   - NUMBER > 一个数字值配置项, 用于设置基础数值和每级提升的数值
 *   - STRING > 玩家可自由输入的一串字符串
 *   - DROPDOWN > 允许用户从预定义的配置项列表中选取其中一项
 *   - LIST > 允许用户从预定义的配置项列表中选取一项或多项内容 
 * 
 * 更多详细信息可于 <a href="http://eniripsa96.github.io/SkillAPI/javadoc/?com.sucy.skill.dynamic.custom:EditorOption">JavaDocs</a> 中查阅
 *
 * @return 在编辑器中显示的可配置的设置项列表
 */
List<EditorOption> getOptions();

/**
 * 应用该组件后的效果, 作为一个 Condition(触发条件) 时, 筛选出符合条件的目标, 
 * 作为一个 Target(目标选择) 时, 定义新的目标,
 * 或者在作为一个 Mechanic(机制) 时对当前的目标进行一番操作. 
 *
 * 返回值决定技能是否释放. 不管出于任何原因, 未满足您想要的技能释放条件, 您都应该返回 false. 其他情况下, 返回 true 吧. 
 *
 * @param caster  技能施法者
 * @param level   施法技能等级
 * @param targets 被执行的目标
 *
 * @return 若执行返回 true, 若不满足条件返回 false
 */
public boolean execute(LivingEntity caster, int level, List<LivingEntity> targets);
```
## Step 3 - 将动态组件包含在您的 SkillAPI 子插件的对应方法中
请查阅 [开发子插件](https://github.com/Eniripsa96/SkillAPI/wiki/_Tutorial-Coding-Plugins#step-4---provide-dynamic-components)
## Step 4 - Test
在完成上述步骤后启动您的测试服, 此时您的动态组件应当已经被加载入 SkillAPI. 检查位于 `plugins/SkillAPI/tool-config.json` 的配置文件, 您的动态组件及其可配置项应位于文件中. 将该 JSON 文件拖入动态编辑其中, 您的动态组件应当已成为编辑器的一个可选项目. 使用它创造一个技能然后试一试吧!

## 示例动态组件
这是一个带有所有可配置项的 爆炸(Explosion) 机制的重制版示例:
```java
import com.google.common.collect.ImmutableList;
import com.sucy.skill.dynamic.ComponentType;
import com.sucy.skill.dynamic.custom.CustomEffectComponent;
import com.sucy.skill.dynamic.custom.EditorOption;
import org.bukkit.Location;
import org.bukkit.entity.LivingEntity;

import java.util.List;

public class CustomExplosionMechanic extends CustomEffectComponent {
    private static final String POWER  = "power";
    private static final String DAMAGE = "damage";
    private static final String FIRE   = "fire";

    @Override
    public String getKey() {
        return "custom explosion";
    }

    @Override
    public ComponentType getType() {
        return ComponentType.MECHANIC
    }

    @Override
    public String getDescription() {
        return "Causes an explosion at the current target\'s position";
    }

    @Override
    public List<EditorOption> getOptions() {
        return ImmutableList.of(
                EditorOption.number(
                        "power",
                        "Power",
                        "The strength of the explosion",
                        3,
                        0),
                EditorOption.dropdown(
                        "damage",
                        "Damage Blocks",
                        "Whether or not to damage blocks with the explosion",
                        ImmutableList.of("False", "True")),
                EditorOption.dropdown(
                        "fire",
                        "Fire",
                        "Whether or not to set affected blocks on fire",
                        ImmutableList.of("False", "True"))
        );
    }

    @Override
    public boolean execute(LivingEntity caster, int level, List<LivingEntity> targets) {
        if (targets.size() == 0) {
            return false;
        }
        final double power = parseValues(caster, POWER, level, 4);
        final boolean fire = settings.getBool(FIRE, false);
        final boolean damage = settings.getBool(DAMAGE, false);
        for (final LivingEntity target : targets) {
            final Location loc = target.getLocation();
            target.getWorld().createExplosion(loc.getX(), loc.getY(), loc.getZ(), (float) power, fire, damage);
        }
        return true;
    }
}
```

然后这是一个 几率(Chance) 触发条件的重制版示例:
```java
import com.google.common.collect.ImmutableList;
import com.sucy.skill.dynamic.ComponentType;
import com.sucy.skill.dynamic.custom.CustomEffectComponent;
import com.sucy.skill.dynamic.custom.EditorOption;
import org.bukkit.entity.LivingEntity;

import java.util.List;
import java.util.Random;
import java.util.stream.Collectors;

public class CustomChanceCondition extends CustomEffectComponent
{
    private static final String CHANCE = "chance";
    private static final Random random = new Random();

    @Override
    public String getKey() {
        return "custom chance";
    }

    @Override
    public ComponentType getType() {
        return ComponentType.CONDITION;
    }

    @Override
    public String getDescription() {
        return "Rolls a change to apply child components";
    }

    @Override
    public List<EditorOption> getOptions() {
        return ImmutableList.of(
                EditorOption.number(
                        "chance",
                        "Chance",
                        "The change to execute children as a percentage. \"25\" would be 25%.",
                        25,
                        0)
        );
    }

    @Override
    public boolean execute(final LivingEntity caster, final int level, final List<LivingEntity> targets) {
        final double chance = parseValues(caster, CHANCE, level, 25) / 100.0;
        final List<LivingEntity> passed = targets.stream()
                .filter(target -> random.nextDouble() < chance)
                .collect(Collectors.toList());

        return !passed.isEmpty() && executeChildren(caster, level, passed);
    }
}
```