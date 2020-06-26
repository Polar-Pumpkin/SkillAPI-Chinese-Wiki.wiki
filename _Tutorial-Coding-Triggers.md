## 第 1 步 - 实现 CustomTrigger 接口
开始创建您的自定义触发器, 您需要创建一个实现了 CustomTrigger 接口的 Java 类. 这是一个由 SkillAPI 提供的接口, 包含所有一个触发器需要正常工作所需的方法.
```java
public class MyTrigger implements CustomTrigger
```
## 第 2 步 - 实现方法
现在您实现了接口, 您需要在类中添加所有所需的方法. 您的 IDE 或许会自动生成这些内容. 所需实现的方法有:
```java
/**
 * @return 您的触发器的唯一 ID (您将在技能的 .yml 文件中用到它)
 */
String getKey();

/**
 * @return 与触发器有关的事件
 */
Class<E> getEvent();

/**
 * @return 在编辑器中所展示的您的触发器的简介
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
 * 使用事件中的信息和触发器本身的设置来决定是否触发该触发器以执行下一步内容.
 * 举个例子, 一个触发器处理当某物被攻击且造成的伤害高于某个阈值(可能来自技能设置)时返回 true.
 *
 * @param event - 该触发器处理的事件
 * @param level - 所属技能的等级
 * @param settings - 所属技能中所定义的设置数据
 * @return 若条件满足, 返回 true 以激活技能, 其他情况下返回 false
 */
boolean shouldTrigger(final E event, final int level, final Settings settings);

/**
 * 从事件中读取数据然后向施法者的属性值中提供数据. 
 * 可以在技能内中使用以实现更灵活的效果. 其中一种示例为基本触发器中的 Launch(射击) 触发器会提供被发射出的投掷物的速度,
 * 因此机制可以用等速的其他投掷物来替换它.
 *
 * @param event 事件实例
 * @param data 需要填充的施法者的属性数据
 */
void setValues(final E event, final Map<String, Object> data);

/**
 * 决定事件中谁会被认定为施法者
 *
 * @param event 事件实例
 * @return 需要将触发器应用其上的实例
 */
LivingEntity getCaster(final E event);

/**
 * 根据事件获取谁将成为目标
 *
 * @param event 事件实例
 * @param settings 技能设置数据
 * @return 被触发器影响到的目标 (初始目标)
 */
LivingEntity getTarget(final E event, final Settings settings);
```
## 第 3 步 - 将触发器包含在您的 SkillAPI 子插件的对应方法中
请查阅 [开发子插件](https://github.com/Eniripsa96/SkillAPI/wiki/_Tutorial-Coding-Plugins#step-4---provide-dynamic-components)
## 第 4 步 - 测试
在完成上述步骤后启动您的测试服, 此时您的触发器应当已经被加载入 SkillAPI. 检查位于 `plugins/SkillAPI/tool-config.json` 的配置文件, 您的触发器及其可配置项应位于文件中. 将该 JSON 文件拖入动态编辑其中, 您的触发器应当已成为编辑器的一个可选项目. 使用您的触发器创造一个技能然后试一试吧!

## 示例触发器
这是一个带有所有可配置项的 技能伤害(Skill Damage) 触发器的重制版示例:
```java
import com.google.common.collect.ImmutableList;
import com.sucy.skill.api.Settings;
import com.sucy.skill.api.event.SkillDamageEvent;
import com.sucy.skill.dynamic.ComponentType;
import com.sucy.skill.dynamic.custom.CustomTrigger;
import com.sucy.skill.dynamic.custom.EditorOption;
import org.bukkit.entity.LivingEntity;

import java.util.List;
import java.util.Map;

public class CustomSkillDealtTrigger implements CustomTrigger<SkillDamageEvent> {

    @Override
    public String getKey() {
        return "SKILL_DAMAGE";
    }

    @Override
    public ComponentType getType() {
        return ComponentType.TRIGGER;
    }

    @Override
    public String getDescription() {
        return "Applies skill effects when a player deals damage with a skill.";
    }

    @Override
    public List<EditorOption> getOptions() {
        return ImmutableList.of(
                EditorOption.dropdown(
                        "target",
                        "Target Caster",
                        "True makes children target the caster. False makes children target the entity.",
                        ImmutableList.of("True", "False")),
                EditorOption.number(
                        "dmg-min",
                        "Min Damage",
                        "The minimum damage that needs to be dealt",
                        0,
                        0),
                EditorOption.number(
                        "dmg-max",
                        "Max Damage",
                        "The maximum damage that can be dealt",
                        999,
                        0),
                EditorOption.text(
                        "category", 
                        "Category", 
                        "The type of skill damage to apply for. Leave this empty to apply to all skill damage",
                        "default")
        );
    }

    @Override
    public Class<SkillDamageEvent> getEvent() {
        return SkillDamageEvent.class;
    }

    @Override
    public boolean shouldTrigger(final SkillDamageEvent event, final int level, final Settings settings) {
        final double min = settings.getDouble("dmg-min", 0);
        final double max = settings.getDouble("dmg-max", 999);
        final List<String> types = settings.getStringList("category");
        final boolean empty = types.isEmpty() || types.get(0).isEmpty();

        return event.getDamage() >= min && event.getDamage() <= max &&
                (empty || types.contains(event.getClassification()));
    }

    @Override
    public LivingEntity getCaster(final SkillDamageEvent event) {
        return event.getDamager();
    }

    @Override
    public LivingEntity getTarget(final SkillDamageEvent event, final Settings settings) {
        final boolean isUsingTarget = settings.getString("target", "true").equalsIgnoreCase("false");

        return isUsingTarget ? event.getTarget() : event.getDamager();
    }

    @Override
    public void setValues(final SkillDamageEvent event, final Map<String, Object> data) {
        data.put("api-dealt", event.getDamage());
    }
}
```