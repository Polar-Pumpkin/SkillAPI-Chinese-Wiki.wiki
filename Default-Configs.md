## 全局配置文件
```yaml
Accounts:
  #
  # 用于 GUI 显示的主职业组
  main-class-group: class
  #
  # 允许每一个职业拥有一个 "账户", 通过 "/class switch" 命令以在多职业之间切换.
  # 有一个备选方案即通过 "/class acc <id>" 来视为单个职业同时学习并使账户与职业之间更易关联.
  # 若您只有一个职业并将其转职, 该功能将不会很好地工作.
  # (该段存疑, 若读者有更好的译文希望能反馈给我, 感谢!)
  one-per-class: false
  #
  # 单个用户可拥有的最大账户数量
  max-accounts: 3
  #
  # 拥有指定权限的用户可拥有的最大账户数量
  # 必须遵从该格式: '<权限节点>:<数量>'
  perm-accounts:
  - 'skillapi.account.admin:10'
#
# 虽然 Targeting 设置大多数情况下并不需要修改,
# 但是若您使用此功能可以在目标选择中更快的筛除友军.
Targeting:
  #
  # 是否所有的怪物都是敌人.
  # 若您使用 僵尸/蜘蛛/以及其它怪物 作为宠物的话,
  # 您不应该启用此功能.
  # 若您希望在特定世界中启用此功能, 请用列表格式列出该世界, 例如:
  # monsters-enemy:
  # - world1
  # - world2
  monsters-enemy: false
  #
  # 是否所有被动生物都是盟友.
  # 若您使用一些被动生物作为敌人的话,
  # 您不应该启用此功能.
  # 若您希望在特定世界中启用此功能, 请用列表格式列出该世界, 例如:
  # passive-ally:
  # - world1
  # - world2
  passive-ally: false
  #
  # 是否所有玩家都是盟友.
  # 若您的服务器包含任何 PvP 元素, 此功能不应被启用.
  # 若您希望在特定世界中启用此功能, 请用列表格式列出该世界, 例如:
  # player-ally:
  # - world1
  # - world2
  player-ally: false
  #
  # 是否通过 Parties 检查玩家盟友
  parties-ally: false
  #
  # 法术是否对 NPC 有效
  affect-npcs: false
  #
  # 法术是否对 盔甲架 有效
  affect-armor-stands: false
#
Saving:
  #
  # 是否启用定时保存
  auto-save: false
  #
  # 多少分钟进行一次自动保存
  minutes: 30
  #
  # 是否使用 SQL 数据库保存数据
  sql-database: false
  #
  # 链接数据库的详细信息
  sql-details:
    host: localhost
    port: 54321
    database: plugins
    username: username
    password: password
    # 等待从 SQL 数据库中读取数据的延时, 单位是 刻(Ticks).
    # 可用于为其他子服务器腾出时间来同步数据. 请注意:
    # 这与服务器启动时加载数据不同, 因为服务器启动时玩家并不会从其他子服链接至此服务器.
    delay: 0
#
Classes:
  #
  # 是否使用 SkillAPI 自带的生命系统
  modify-health: true
  #
  # 在未选择职业时玩家的默认生命值
  classless-hp: 20
  #
  # 是否显示自动升级的被动技能
  show-auto-skills: false
  #
  # 是否启用属性系统
  attributes-enabled: false
  #
  # 是否可以降级属性并退还属性点
  attributes-downgrade: false
  #
  # 将在玩家升级时释放的动态技能,
  # 允许您使用动态机制来提升效果.
  # 若不存在该名字的技能, 什么都不会发生.
  # 对于达到特定级别而执行不同效果, 请使用条件: 等级.
  level-up-skill: 'lvlup'
#
Mana:
  #
  # 是否使用 SkillAPI 自带的法力值系统
  enabled: true
  #
  # 法力值回复速度, 秒
  freq: 1
#
Skills:
  #
  # 是否可以降级技能
  allow-downgrade: true
  #
  # 是否在释放技能时发送提示信息
  show-messages: true
  #
  # 向周边玩家发送技能释放提示信息的半径
  message-radius: 20
  #
  # 当伤害被攻击性或防御性 buff/debuff 格挡时
  # 是否可以反伤
  knockback-no-damage: false
  #
  # 在动态技能使用方块机制时需要被忽略的方块
  # 以*结尾的值可视为包含该值的所有方块
  block-filter:
  - 'chest'
  - 'ender chest'
  - 'trapped chest'
  - 'redstone*'
  - 'wall sign'
  - 'sign post'
#
Items:
  #
  # 是否从 Lore 中检查职业, 等级以及属性要求
  lore-requirements: false
  #
  # 是否从 Lore 中检查技能要求
  skill-requirements: false
  #
  # 是否从 Lore 中检查属性增益
  lore-attributes: false
  #
  # 是否在玩家无法使用该武器时自动掉出背包
  drop-weapon: false
  #
  # Lore 中用于要求特定职业的内容格式
  lore-class-text: 'Class Req: '
  #
  # Lore 中用于要求特定技能的内容格式
  lore-skill-text: 'Requires {skill}: '
  #
  # Lore 中用于要求特定等级的内容格式
  lore-level-text: 'Level Req: '
  #
  # Lore 中用于阻止特定职业使用的内容格式
  lore-exclude-text: 'Excluded Class: '
  #
  # Lore 中用于要求特定属性的内容格式
  lore-attribute-text: '{attr} Req: '
  #
  # Lore 中用于附加特定属性的内容格式
  attribute-text: '{attr}: '
  #
  # 背包中将会进行条件要求检查的物品格位.
  # 手持物品不需要在此选项中配置, 因为手持物品的位置是不断变化的
  # 关于各个各位所对应位置的介绍见下:
  # 0-8 = 快捷栏
  # 9-35 = 背包内部
  # 36 = 靴子
  # 37 = 护腿
  # 38 = 胸甲
  # 39 = 头盔
  # 40 = 副手
  slots:
  - 36
  - 37
  - 38
  - 39
  - 40
#
GUI:
  #
  # 是否锁定玩家的生命栏为 10 颗心
  # 这不会影响玩家的实际生命值, 只是显示为 10 颗心
  old-health-bar: false
  #
  # 是否强制 SkillAPI 覆写其他插件的生命栏压缩设置
  force-scaling: false
  #
  # 此配置选项决定在有需要的情况下将会使用 等级栏 表示什么.
  # 可选项: none(无), mana(法力值), level(等级)
  level-bar: none
  #
  # 此配置选项决定在有需要的情况下将会使用 饱食度栏 表示什么.
  # 可选项: none(无), mana(法力值), exp(经验值)
  food-bar: none
  #
  # 是否使用 Action Bar
  use-action-bar: false
  #
  # 需要在 Action Bar 展示的信息内容.
  # 可用变量:
  #   {combo}       - 玩家当前的连击
  #   {class}       - 玩家当前主职业
  #   {level}       - 玩家当前主职业的等级
  #   {exp}         - 玩家当前主职业的经验值
  #   {expReq}      - 玩家当前主职业总共需要的经验值
  #   {expLeft}     - 玩家当前主职业升级所需的经验值
  #   {health}      - 玩家当前生命值
  #   {maxHealth}   - 玩家当前最大生命值
  #   {mana}        - 玩家当前法力值
  #   {maxMana}     - 玩家当前最大法力值
  #   {name}        - 玩家名
  #   {attr}        - 玩家当前属性点
  #   {sp}          - 玩家当前主职业的技能点
  #   {value:<关键词>} - 玩家指定技能的值
  action-bar-text: '{combo}'
  #
  # 是否使用 Title 消息
  title-enabled: false
  #
  # Title 消息的持续时间
  title-duration: 3
  #
  # Title 消息淡入的时间
  title-fade-in: 0.5
  #
  # Title 消息淡出的时间
  title-fade-out: 0.5
  #
  # 使用 Title 发布的信息内容.
  # 第二行代表使用 Subtitle 发布.
  # 可选项:
  #   level_up
  #   exp_gained
  #   exp_lost
  #   status
  title-messages:
  - level_up
  - exp_lost
  #
  # 是否使用计分板展示职业信息
  scoreboard-enabled: true
  #
  # 是否在玩家名字前添加前缀表示他们所属的职业
  show-class-name: true
  #
  # 是否在玩家名字后添加后缀表示他们的职业等级
  show-class-level: true
  #
  # 在上一个配置选项启用时, .
  # 将会以此格式显示: {玩家等级} {此处配置的文本}
  class-level-text: 'Level'
#
Casting:
  #
  # 主要施法设置开关
  enabled: false
  #
  # 是否使用 技能栏 协助施法系统.
  # 当启用时:
  # - 左/右 单击物品将打开技能栏
  # - 通过技能树分配技能
  # - 在技能栏中悬停可查看预览
  # - 限制技能栏中的技能数量
  # 当禁用时:
  # - 左/右 单击循环显示技能
  # - 在物品上悬停时查看预览
  # - 对技能没有限制 (虽然使循环显示的方式很难找到想要的技能)
  bars: true
  #
  # 是否使用 战斗模式 协助施法系统. 以下是关于该系统的详细信息:
  # - 指定的格位将成为开关
  # - 可以选择滑过或交互(左键, 右键, 或丢弃) 在战斗模式和传统模式之间切换
  # - 在战斗模式, 技能栏将会常驻显示
  # - 在传统模式, 将不会展示技能
  # - 传统模式和战斗模式下的背包内容会分开存储
  # - 战斗模式将使用技能栏相关的设置
  combat: false
  #
  # 全局中在技能释放后的冷却
  cooldown: 0
  #
  # 关于用于表示法术将会在何处释放的特效相关设置
  cast-indicator:
    #
    # 该功能是否启用
    enabled: true
    #
    # 粒子特效将会多密集的设置.
    # 密度值设置越高将会释放越多的粒子效果. 
    # 单位: 颗粒子每方块
    density: 1
    #
    # 每秒钟将会释放多少粒子效果
    frequency: 10
    #
    # 每秒发生多少次每方块的位置示标动画
    animation: 1
    #
    # 当捕捉到目标时释放的粒子效果
    particle:
      particle: 'crit'
      dx: 0
      dy: 0
      dz: 0
      speed: 0
      amount: 1
  #
  # 技能物品常驻的格位, 值必须在 1-9 范围内
  slot: 9
  #
  # 用于展示在施法格位的物品.
  # 当不使用技能栏时, 仅当没有可用技能释放时展示此物品.
  item:
    type: BOOK
    data: 0
    durability: 0
    name: '&dSkills'
    lore:
    - ''
    - '&6Left Click&2 - First skill set'
    - '&6Right Click&2 - Second skill set'
    - '&6Q&2 - Organize skills'
  #
  # 此物品将被展示在 技能栏 GUI 中用于介绍 吟唱技能栏
  hover-item:
    type: BOOKSHELF
    data: 0
    durability: 0
    name: '&6Hover Bar'
    lore:
    - ''
    - 'Skills in this row will'
    - 'be usable via left clicking'
    - 'the cast item and will let'
    - 'you see where they will hit'
    - 'before casting them.'
  #
  # 此物品将被展示在 技能栏 GUI 中用于介绍 瞬发技能栏
  instant-item:
    type: BOOKSHELF
    data: 0
    durability: 0
    name: '&6Instant Bar'
    data: 0
    durability: 0
    name: '&6Instant Bar'
    lore:
    - ''
    - 'Skills in this row will'
    - 'be usable via right clicking'
    - 'the cast item and will be'
    - 'cast immediately when switching'
    - 'to their slot.'
#
Click Combos:
  #
  # 是否使用按键组合连击
  enabled: false
  #
  # 是否允许玩家自定义他们的按键组合设置
  allow-custom: false
  #
  # 在技能未分配按键时是否自动为技能分配按键组合.
  # 当禁用时, 仅技能被配置为按键组合或使用指令设置组合后才有效.
  auto-assign: true
  #
  # 是否允许左键触发
  use-click-left: true
  #
  # 是否允许右键触发
  use-click-right: true
  #
  # 是否允许潜行状态下单击触发
  use-click-shift: false
  #
  # 是否允许潜行状态下右键触发
  # 若启用此配置选项, 将会自动禁用 use-click-shift 配置选项
  use-click-right-shift: false
  #
  # 是否允许潜行状态下左键触发
  # 若启用此配置选项, 将会自动禁用 use-click-shift 配置选项
  use-click-left-shift: false
  #
  # 是否允许跳跃触发
  use-click-space: false
  #
  # 是否允许 Q 键丢弃触发
  # 若启用此配置选项, 将自动禁用通过 Q 键将物品丢出菜单外.
  use-click-q: false
  #
  # 按键组合的最大长度
  combo-size: 4
  #
  # 在一次连击重置前的等待时间, 以秒为单位
  click-time: 1.0
#
Skill Bar:
  #
  # 是否启用技能栏
  enabled: false
  #
  # 是否在技能栏显示技能冷却
  show-cooldown: true
  #
  # 用于在技能栏中占位的空白技能物品
  empty-icon:
    material: PUMPKIN_SEEDS
    data: 0
    text: '&7Unassigned'
  #
  # 默认情况下的技能栏格位开放设置
  # 玩家允许自定义解锁技能栏格位
  layout:
    1:
      skill: true
      locked: false
    2:
      skill: true
      locked: false
    3:
      skill: true
      locked: false
    4:
      skill: true
      locked: false
    5:
      skill: true
      locked: false
    6:
      skill: false
      locked: false
    7:
      skill: false
      locked: false
    8:
      skill: false
      locked: false
    9:
      skill: false
      locked: false
#
Experience:
  #
  # 职业经验是否使用自然掉落的经验值填充
  # 请注意: 任何形式掉落的经验值都不会被计入职业经验值,
  # 只有启用的经验源产生的经验值才会被记入. 默认情况下, 只有怪物死亡产生的自然经验.
  use-exp-orbs: true
  #
  # 是否阻止通过刷怪笼刷出的怪物获取职业经验
  block-mob-spawner: true
  #
  # 是否阻止通过刷怪蛋刷出的怪物获取职业经验
  block-mob-egg: true
  #
  # 是否阻止在创造模式下获取职业经验
  block-creative: true
  #
  # 是否在获得经验时发送提示信息
  exp-message-enabled: true
  #
  # 是否在升级时发送提示信息
  level-message-enabled: true
  #
  # 是否在因死亡而失去经验值时发送提示信息
  lose-exp-message: true
  #
  # 死亡不会丢失经验的世界列表
  lose-exp-blacklist:
  - 'pvpWorld'
  #
  # 此公式用于计算所需的经验值
  # 公式为: x*lvl*lvl + y*lvl + z
  formula:
    x: 1
    y: 8
    z: 16
  #
  # 是否使用自定义公式
  use-custom: false
  #
  # 请在自定义计算公式中使用 'lvl' 代表玩家当前的等级
  # 请注意: 此公式不使用 x, y, 或 z 变量值.
  # 请在公式中直接输入数字.
  custom-formula: '25(1.1^(lvl-1))'
  #
  # 每种怪物掉落的经验值
  # 当 Exp-orbs 启用时, 将忽略此配置选项中定义的值
  yields:
    blaze: '10'
    cavespider: '5'
    creeper: '3'
    elderguardian: '10'
    enderdragon: '400'
    enderman: '5'
    endermite: '3'
    evoker: '10'
    ghast: '5'
    giant: '20'
    guardian: '10'
    husk: '2'
    irongolem: '10'
    magmacube: '1'
    pigzombie: '5'
    player: '5'
    shulker: '5'
    silverfish: '2'
    skeleton: '3'
    slime: '1'
    spider: '3'
    stray: '5'
    vex: '3'
    vindicator: '5'
    witch: '3'
    wither: '500'
    witherskeleton: '5'
    zombie: '2'
#
# 当加载 SkillAPI 时各模块的日志等级
# 若要测试 技能/职业, 请尝试将其略升至 1-5
Logging:
  #
  # 属性加载日志
  attribute-load: 0
  #
  # 攻击/防御性 Buff/Debuff 生效日志
  buff: 0
  #
  # 技能与职业激活日志
  registration: 0
  #
  # Gui 更新日志
  gui: 0
  #
  # 法力值更新日志
  mana: 0
#
Worlds:
  #
  # 是否启用世界限制
  enable: false
  #
  # 是否将世界列表视为 在此世界启用, 即白名单列表
  # 若设置为 true, 仅处于指定世界的玩家允许使用 SkillAPI
  # 若设置为 false, 任何不处于指定世界的玩家都允许使用 SkillAPI
  use-as-enabling: true
  #
  # 指定世界列表
  worlds:
  - world
```
## 语言文件 language.yml
```yaml
# ---------------------------------------------- #
#              语  言  配  置  文  件             #
# ---------------------------------------------- #
# 若您不确定该如何编辑此文件,                      #
# 但是想更改插件发送的提示信息文本,                 #
# 请浏览 BukkitDev 页面:                          #
# http://dev.bukkit.org/bukkit-plugins/skillapi/ #
# 然后阅读配置文件教程相关内容.                    #
# ---------------------------------------------- #
Notifications:
  cast: '&6{player} &2has cast &6{skill}'
  gain-exp: '&2You have gained &6{exp} experience'
  gain-lvl: '&6Level Up! &2You are now a &6level {level} {class}'
  lose-exp: '&4You have lost &6{exp} {class} &4experience'
Errors:
  on-cooldown: '&6{skill} &4cooldown - &6{cooldown} &4seconds left'
  no-mana: '&4You need &6{missing} &4more mana'
  no-skills: '&4That class does not have any skills'
  cannot-use: '&4You cannot equip that item'
GUI:
  attribute-title: 'Attributes ({points} points)'
  skill-tree: '{class}'
  skill-class-list: '{player}'
Skill Tree:
  title: '{name} ({level}/{max})'
  type: '&2Skill Type: &6{name}'
  requirement:
    met: '&2'
    not-met: '&4'
  attribute:
    changing: '&6{value} -> {new}'
    not-changing: '&6{value}'
  layout:
  - '&d{name} &7({level}/{max})'
  - '&2Type: &6{type}'
  - ''
  - '{req:lvl}Level: {attr:level}'
  - '{req:cost}Cost: {attr:cost}'
  - ''
  - '&2Mana: {attr:mana}'
  - '&2Cooldown: {attr:cooldown}'
  - '&2Range: {attr:range}'
  - ''
  - '&2Details: &7{desc:1}'
  - '&7{desc:2-x}'
Stats:
  health: '&2Health'
  points: '&2SP'
  level: '&2Level'
  exp: '&2Exp'
  attrib: '&2AP'
Status:
  silenced: '&4You are silenced for another &6{duration} &4seconds'
  stunned: '&4You are stunned for another &6{duration} &4seconds'
  rooted: '&4You are rooted for another &6{duration} &4seconds'
  disarmed: '&4You are disarmed for another &6{duration} &4seconds'
  invincible: '&4That target is invincible for another &6{duration} &4seconds'
  absorbed: '&4That target is absorbing attacks to gain health for another &6{duration} &4seconds'
  channeling: '&4You are still channeling for another &6{duration} &4seconds'
Combo:
  left: '&6Left'
  right: '&6Right'
  shift: '&6Shift'
```
## 属性配置文件 attributes.yml
```yaml
# Attributes.yml
#
# 关于此文件的详细信息, 请浏览
# http://dev.bukkit.org/bukkit-plugins/skillapi/pages/attributes/
#
# 目前可用的属性列表:
#   health           - 玩家的最大生命值
#   mana             - 玩家的最大法力值
#   mana-regen       - 玩家的法力回复速度
#   physical-damage  - 不使用技能造成的伤害
#   physical-defense - 防御不使用技能的伤害
#   skill-damage     - 技能造成的伤害
#   skill-defense    - 防御技能造成的伤害
#   move-speed       - 玩家的移动速度
vitality:
  display: 'Vitality'
  max: 999
  icon: 'ink sack'
  icon-data: 1
  icon-lore:
  - '&6Vitality &7(&2{amount}&7)'
  - ''
  - '&7Grants 1 health per'
  - '&7point invested.'
  global:
    condition: {}
    mechanic: {}
    target: {}
  stats:
    health: 'a+v'
spirit:
  display: 'Spirit'
  max: 999
  icon: 'ink sack'
  icon-data: 6
  icon-lore:
  - '&6Spirit &7(&2{amount}&7)'
  - ''
  - '&7Grants 1 mana and 2.5%'
  - '&7mana regeneration per'
  - '&7point invested.'
  global:
    condition: {}
    mechanic: {}
    target: {}
  stats:
    mana: 'a+v'
    mana-regen: 'a*0.025+1*v'
intelligence:
  display: 'Intelligence'
  max: 999
  icon: 'ink sack'
  icon-data: 5
  icon-lore:
  - '&6Intelligence &7(&2{amount}&7)'
  - ''
  - '&7Grants 2.5% increased'
  - '&7skill damage per point'
  - '&7invested.'
  global:
    condition: {}
    mechanic:
      Damage-value: 'a*0.025+1*v'
    target: {}
dexterity:
  display: 'Dexterity'
  max: 999
  icon: 'ink sack'
  icon-data: 10
  icon-lore:
  - '&6Dexterity &7(&2{amount}&7)'
  - ''
  - '&7Grants 2.5% increased'
  - '&7range per point invested.'
  global:
    condition: {}
    mechanic: {}
    target:
      Cone-range: 'a*0.025+1*v'
      Linear-range: 'a*0.025+1*v'
      Location-range: 'a*0.025+1*v'
      Nearest-radius: 'a*0.025+1*v'
      Single-range: 'a*0.025+1*v'
strength:
  display: 'Strength'
  max: 999
  icon: 'ink sack'
  icon-data: 14
  icon-lore:
  - '&6Strength &7(&2{amount}&7)'
  - ''
  - '&7Grants 2.5% increased'
  - '&7non-skill damage per'
  - '&7point invested.'
  global:
    condition: {}
    mechanic: {}
    target: {}
  stats:
    physical-damage: 'a*0.025+1*v'
```
## 组配置文件 groups.yml
```yaml

# 职业组设置
# 若有伴随着不存在于此的新组的新职业被加载,
# 新组相关配置将会自动添加到该文件中.
class: 

  # 新加入该组玩家的起始职业.
  # "none" 代表无职业
  default: 'none'

  # 转职为该组中职业所需的权限.
  # "none" 代表无权限要求
  permission: 'none'

  # 当玩家转职入子职业后是否重置他们的等级和技能点为起始值
  profess-reset: 'false'

  # 玩家是否可以使用重置命令重置该职业
  can-reset: 'true'

  # 转职入该组中的职业后, 是否使用计分板显示详细信息.
  # 必须现在主配置文件中启用计分板功能.
  show-scoreboard: 'true'

  # 死亡后掉落的经验值百分比.
  # 此功能不会导致玩家降级.
  exp-lost-on-death: 0.0

  # 玩家起始时拥有的技能点数量
  starting-points: 1

  # 玩家每升一级获得的技能点数量.
  # 您可以使用小数以达到每隔几级获得一技能点的效果.
  # 例如 0.2, 若设置为此值, 将每5级给予玩家一技能点.
  # 若启用了 use-custom-points 配置选项, 此值将会被忽略
  points-per-level: 1

  # 玩家起始时拥有的属性点数量
  starting-attribs: 0

  # 玩家每升一级获得的属性点数量.
  # 您可以使用小数以达到每隔几级获得一属性点的效果.
  # 例如 0.2, 若设置为此值, 将每5级给予玩家一技能点.
  # 若启用了 use-custom-attribute-points 配置选项, 此值将会被忽略
  attribs-per-level: 1

  # 该组中相同职业的玩家们将互相视为盟友并且不可互相攻击
  friendly: 'false'

  # 是否使用自定义技能点分配方案.
  # 当启用时, 升级技能点将基于下一配置选项中配置的方案来分发
  # 而不是上文 points-per-level 配置选项中定义的每升一级给予若干技能点
  use-custom-points: 'false'

  # 配置当玩家达到指定等级时获得的技能点.
  # 仅当 use-custom-points 配置选项被设置为 "true" 时有效.
  # 左侧代表要求等级.
  # 右侧代表给予的技能点数量.
  custom-points: 
    5: 1
    10: 1
    15: 1
    20: 1

  # 是否使用自定义属性点分配方案.
  # 当启用时, 升级属性点将基于下一配置选项中配置的方案来分发
  # 而不是上文 attribs-per-level 配置选项中定义的每升一级给予若干属性点
  use-custom-attribute-points: 'false'

  # 配置当玩家达到指定等级时获得的属性点.
  # 仅当 use-custom-attribute-points 配置选项被设置为 "true" 时有效.
  # 左侧代表要求等级.
  # 右侧代表给予的属性点数量.
  custom-attribute-points: 
    5: 1
    10: 1
    15: 1
    20: 1
```
## 命令配置文件 commands.yml
```yaml
class: 
  name: 'class'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
acc: 
  name: 'acc'
  description: 'Changes account'
  permission: 'skillapi.basic'
  args: '<accountId>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    account-changed: '&2Your account has been changed'
bind: 
  name: 'bind'
  description: 'Binds a skill'
  permission: 'skillapi.basic'
  args: '<skill>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    skill-bound: '&6{skill} &2has been bound to &6{item}'
    not-skill: '&4You do not have that skill'
cast: 
  name: 'cast'
  description: 'Casts a skill'
  permission: 'skillapi.basic'
  args: '<skill>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    not-unlocked: '&cYou cannot cast that skill'
    not-skill: '&cThat is not a valid skill name'
clearbind: 
  name: 'clearbind'
  description: 'Clears skill binds'
  permission: 'skillapi.basic'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
customize: 
  name: 'customize'
  description: 'Opens GUI editor'
  permission: 'skillapi.gui'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
exp: 
  name: 'exp'
  description: 'Gives players exp'
  permission: 'skillapi.level'
  args: '[player] <amount> [group]'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    received-exp: '&2You have received &6{exp} experience &2from &6{player}'
    not-player: '&cThat is not a valid player name'
    gave-exp: '&2You have given &6{player} {exp} experience'
info: 
  name: 'info'
  description: 'Shows class info'
  permission: 'skillapi.basic'
  args: '[player]'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    title: '&8--&2 {player} &8-----------'
    separator: '&8----------------------------'
    category: '&6{group}&7: '
    profession: '&bLv{level} &2{profession}'
    exp: '&bExp &2{exp}'
    end: '&8----------------------------'
    no-class: '&7Not Professed'
level: 
  name: 'level'
  description: 'Gives players levels'
  permission: 'skillapi.level'
  args: '[player] <amount> [group]'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    received-level: '&2You have received &6{level} levels &2from &6{player}'
    not-positive: '&cYou must give a positive amount of levels'
list: 
  name: 'list'
  description: 'Displays accounts'
  permission: 'skillapi.basic'
  args: '[player]'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    title: '&8--&2 {player} &8-----------'
    line: '&7[&6{id}&7] &2Lv&6{level} {class}'
    end: '&8----------------------------'
lore: 
  name: 'lore'
  description: 'Adds lore to item'
  permission: 'skillapi.lore'
  args: '<lore>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    lore-added: '&2The lore has been added to your item'
mana: 
  name: 'mana'
  description: 'Gives player mana'
  permission: 'skillapi.mana'
  args: '[player] <amount>'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    received-mana: '&2You have received &6{mana} mana &2from &6{player}'
options: 
  name: 'options'
  description: 'Views profess options'
  permission: 'skillapi.basic'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    title: '&8--&2 Profess Options &8-----------'
    category: '&6{category}&7: '
    option: '&d{option}&7'
    separator: '&8----------------------------'
    no-options: '&7None'
    end: '&8----------------------------'
points: 
  name: 'points'
  description: 'Gives player points'
  permission: 'skillapi.points'
  args: '[player] <amount>'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    received-points: '&2You have received &6{points} skill points &2from &6{player}'
profess: 
  name: 'profess'
  description: 'Professes classes'
  permission: 'skillapi.basic'
  args: '<class>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    professed: '&2You are now a &6{class}'
    invalid-class: '&cThat is not a valid class'
    cannot-profess: '&cYou cannot profess to this class currently'
    not-available: "&cThere's no profession available at this time"
reload: 
  name: 'reload'
  description: 'Reloads the plugin'
  permission: 'skillapi.reload'
  args: ''
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    done: '&2The plugin has been reloaded'
reset: 
  name: 'reset'
  description: 'Resets account data'
  permission: 'skillapi.basic'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    reset: '&2You have reset your active account data'
    confirm: "&4This will delete your active account's data entirely"
    instructions: '&7Type &6/class reset confirm&7 to continue'
skill: 
  name: 'skill'
  description: 'Shows player skills'
  permission: 'skillapi.basic'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    no-skills: '&cYou have no skills to view'
    map-given: '&2You were given the skill tree map. Hold it in your hand to view skills.'
unbind: 
  name: 'unbind'
  description: 'Unbinds held item'
  permission: 'skillapi.basic'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    skill-unbound: '&6{skill} &2has been unbound from &6{item}'
forceaccount: 
  name: 'forceaccount'
  description: "Changes player's account"
  permission: 'skillapi.force'
  args: '<player> <accountId>'
  sender: 'CONSOLE_ONLY'
  enabled: 'true'
  cooldown: 0
forceattr: 
  name: 'forceattr'
  description: 'Refunds/gives attributes'
  permission: 'skillapi.force'
  args: '<player> [attr] [amount]'
  sender: 'CONSOLE_ONLY'
  enabled: 'true'
  cooldown: 0
forcecast: 
  name: 'forcecast'
  description: 'Player casts the skill'
  permission: 'skillapi.force'
  args: '<player> <skill> [level]'
  sender: 'CONSOLE_ONLY'
  enabled: 'true'
  cooldown: 0
forceprofess: 
  name: 'forceprofess'
  description: 'Professes a player'
  permission: 'skillapi.force'
  args: '<player> <class>'
  sender: 'CONSOLE_ONLY'
  enabled: 'true'
  cooldown: 0
forcereset: 
  name: 'forcereset'
  description: 'Resets player data'
  permission: 'skillapi.force'
  args: '<player> [account]'
  sender: 'CONSOLE_ONLY'
  enabled: 'true'
  cooldown: 0
forceskill: 
  name: 'forceskill'
  description: 'Modifies skill levels'
  permission: 'skillapi.force'
  args: '<player> <up|down|reset> <skill>'
  sender: 'CONSOLE_ONLY'
  enabled: 'true'
  cooldown: 0
ap: 
  name: 'ap'
  description: 'Gives attrib points'
  permission: 'skillapi.attrib'
  args: '[player] <amount>'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
  messages: 
    received-points: '&2You have received &6{points} attribute points &2from &6{player}'
attr: 
  name: 'attr'
  description: 'Opens attribute menu'
  permission: 'skillapi.basic'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
bar: 
  name: 'bar'
  description: 'Toggles skill bar'
  permission: 'skillapi.basic'
  args: ''
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
  messages: 
    toggle-off: '&2Your skill bar has been &2disabled'
    toggle-on: '&2Your skill bar has been &6enabled'
    in-creative: '&4You cannot be in creative mode'
switch: 
  name: 'switch'
  description: 'Changes class'
  permission: 'skillapi.basic'
  args: '<class>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: '0'
  messages: 
    account-changed: '&2You have changed classes'
    not-class: '&cThat is not a valid class'
world: 
  name: 'world'
  description: 'Moves to world'
  permission: 'skillapi.world'
  args: '<world>'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: 0
changeclass: 
  name: 'changeclass'
  description: 'Swaps classes'
  permission: 'skillapi.force'
  args: '<player> <group> <class>'
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: 0
backup: 
  name: 'backup'
  description: 'Backs up SQL data'
  permission: 'skillapi.backup'
  args: ''
  sender: 'ANYONE'
  enabled: 'true'
  cooldown: '0'
  messages: 
    backup: '&2Starting backup asynchronously...'
    failed: '&4SQL database backup failed - backed up {amount} entries'
    done: '&2SQL database backup has finished successfully'
scheme: 
  name: 'scheme'
  description: 'Views/sets map schemes'
  permission: 'skillapi.basic'
  args: '[scheme]'
  sender: 'PLAYER_ONLY'
  enabled: 'true'
  cooldown: '0'
```
## 特效配置文件 effects.yml
```yaml
# 这些配置选项将用于自定义粒子效果中的 "形状" 和 "动画"
# 若用于 "形状", 这些配置选项将决定粒子效果的排列方式
# 若用于 "动画", 该公式将计算出粒子效果遵循的路径
single:
  # 确定位置的公式, 可以使用以下值:
  #   t = domain * currentStep / steps
  #   p = currentStep / steps
  #   c = cos(Math.PI * 2 * currentStep * domain / steps)
  #   s = sin(Math.PI * 2 * currentStep * domain / steps)
  formula: 0
  # 由多少颗粒组成 形状/路径
  steps: 1
  # 取样点 (3 代表每 120 度取一个点, 所以它是对称的)
  copies: 1
  # 方向的偏移量 (1 代表一个完整的圆, 0.5 是一个半圆, 以此类推.)
  domain: 1
  # 相对原始坐标的 X 轴偏移
  x: 0
  # 相对原始坐标的 Y 轴偏移
  y: 0
  # 相对原始坐标的 Z 轴偏移
  z: 0
linear:
  formula: 1
  steps: 20
  copies: 1
  domain: 0
  x: 0
  y: 0
  z: 0
linear-quick:
  formula: 1
  steps: 10
  copies: 1
  domain: 0
  x: 0
  y: 0
  z: 0
still:
  formula: 0
  steps: 20
  copies: 1
  domain: 0
  x: 0
  y: 0
  z: 0
one-point:
  formula: 1
  steps: 1
  copies: 1
  domain: 1
  x: 0
  y: 0
  z: 0
two-point:
  formula: 1
  steps: 2
  copies: 1
  domain: 1
  x: 0
  y: 0
  z: 0
three-point:
  formula: 1
  steps: 3
  copies: 1
  domain: 1
  x: 0
  y: 0
  z: 0
one-circle:
  formula: 1
  steps: 20
  copies: 1
  domain: 1
  x: 0
  y: 0
  z: 0
two-circle:
  formula: 1
  steps: 20
  copies: 2
  domain: 1
  x: 0
  y: 0
  z: 0
three-circle:
  formula: 1
  steps: 20
  copies: 3
  domain: 1
  x: 0
  y: 0
  z: 0
one-spiral:
  formula: t
  steps: 20
  copies: 1
  domain: 1
  x: 0
  y: 0
  z: 0
two-spiral:
  formula: t*0.5
  steps: 40
  copies: 1
  domain: 2
  x: 0
  y: 0
  z: 0
three-spiral:
  formula: t*0.333
  steps: 60
  copies: 1
  domain: 3
  x: 0
  y: 0
  z: 0
square:
  formula: 1/c
  steps: 5
  copies: 8
  domain: 0.125
  x: 0
  y: 0
  z: 0
pentagon:
  formula: 1/c
  steps: 5
  copies: 10
  domain: 0.1
  x: 0
  y: 0
  z: 0
hexagon:
  formula: 1/c
  steps: 4
  copies: 12
  domain: 0.08333
  x: 0
  y: 0
  z: 0
```