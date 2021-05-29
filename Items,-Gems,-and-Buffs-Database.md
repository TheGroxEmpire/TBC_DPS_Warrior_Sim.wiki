# Items, Gems, and Buffs Database
Items, gems, and buffs are stored in vectors inside ``Armory.hpp``. To understand how they work, first we need to take a look at the ``Attributes`` and ``Special_stats`` constructors inside ``Attributes.hpp``.
### ``Attributes``
```
Attributes(double strength, double agility) : strength{strength}, agility{agility} {};
```
``Attributes`` vector would take two inputs only: strength and agility. ``Attributes{10, 10}`` for example, would give it 10 strength and 10 agility and ``Attributes{10, 0}`` would give it 10 strength only.

### ``Special_stats``
```
 Special_stats(double critical_strike, double hit, double attack_power, double chance_for_extra_hit = 0.0,
                  double haste = 0.0, double damage_mod_physical = 0, double stat_multiplier = 0,
                  double bonus_damage = 0, double crit_multiplier = 0, double spell_crit = 0,
                  double damage_mod_spell = 0, double expertise = 0.0, double sword_expertise = 0.0, double mace_expertise = 0.0, double axe_expertise = 0.0,
                  double gear_armor_pen = 0)
        : critical_strike{critical_strike}
        , hit{hit}
        , attack_power{attack_power}
        , chance_for_extra_hit(chance_for_extra_hit)
        , haste(haste)
        , damage_mod_physical(damage_mod_physical)
        , stat_multiplier(stat_multiplier)
        , bonus_damage(bonus_damage)
        , crit_multiplier(crit_multiplier)
        , spell_crit(spell_crit)
        , damage_mod_spell(damage_mod_spell)
        , expertise{expertise}
        , sword_expertise{sword_expertise}
        , mace_expertise{mace_expertise}
        , axe_expertise{axe_expertise}
        , gear_armor_pen{gear_armor_pen}
```
Stats such as critical strike, hit, attack_power, etc are handled here in this vector. On this constructor, only ``critical_strike``, ``hit``, and ``attack_power`` that don't get initialized with default value. Stats like ``critical_strike``, ``hit``, ``chance_for_extra_hit``, ``haste``, ``damage_mod_physical``, ``stat_multiplier``, ``crit_multiplier``, ``spell_crit``, and ``damage_mod_spell`` are handled in percent (%) and **not in ratings**. ``haste`` is a bit different as it is a factor rather than literal percent. If we want to input 10% haste we'd have to divide it with 100 first: ``Special_Stats{0, 0, 0, 0, 0.01}``. ``expertise`` here is also **not rating** but literal expertise from ``expertise_rating / 3.9425``.
If we want to give it 2% crit and 40 AP we'd write it like this ``Special_Stats{2, 0, 40}``. It gets a bit long to write if we want to give it stats that are further behind in the vectors e.g., expertise and armor pen. For example, we want to write 100 armor pen on it: ``Special_Stats{0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 100}``.

Sometimes, an item would have ``Hit_effect`` (Procs) or ``Use_effect`` (CD) on it. In those occasion we would input those vector too.
### ``Hit_effect``
```
 Hit_effect(std::string name, Type type, Attributes attribute_boost, Special_stats special_stats_boost,
               double damage, int duration, double cooldown, double probability, double attack_power_boost = 0, int n_targets = 1,
               int armor_reduction = 0, int max_stacks = 0, double ppm = 0.0, bool affects_both_weapons = false)
        : name(std::move(name))
        , type(type)
        , attribute_boost(attribute_boost)
        , special_stats_boost(special_stats_boost)
        , damage(damage)
        , duration(duration)
        , cooldown(cooldown)
        , probability(probability)
        , attack_power_boost(attack_power_boost)
        , n_targets(n_targets)
        , armor_reduction(armor_reduction)
        , ppm(ppm)
        , affects_both_weapons(affects_both_weapons)
        , max_stacks(max_stacks){};
```

### ``Use_effect``
```
Use_effect(std::string name, Effect_socket effect_socket, Attributes attribute_boost,
               Special_stats special_stats_boost, double rage_boost, double duration, double cooldown,
               bool triggers_gcd, std::vector<Hit_effect> hit_effects = std::vector<Hit_effect>(),
               std::vector<Over_time_effect> over_time_effects = std::vector<Over_time_effect>())
        : name(std::move(name))
        , effect_socket(effect_socket)
        , attribute_boost(attribute_boost)
        , special_stats_boost(special_stats_boost)
        , rage_boost(rage_boost)
        , duration(duration)
        , cooldown(cooldown)
        , triggers_gcd(triggers_gcd)
        , hit_effects(std::move(hit_effects))
        , over_time_effects(std::move(over_time_effects)){};
```

## Items

### Armor

```
Armor(std::string name, Attributes attributes, Special_stats special_stats, Socket socket, Set set_name = Set::none,
          std::vector<Hit_effect> hit_effects = std::vector<Hit_effect>(),
          std::vector<Use_effect> use_effects = std::vector<Use_effect>())
        : name(std::move(name))
        , attributes(attributes)
        , special_stats(special_stats)
        , socket(socket)
        , set_name(set_name)
        , hit_effects(std::move(hit_effects))
        , use_effects(std::move(use_effects)){};
```

### Weapons

```
Weapon(std::string name, Attributes attributes, Special_stats special_stats, double swing_speed, double min_damage,
           double max_damage, Weapon_socket weapon_socket, Weapon_type weapon_type,
           std::vector<Hit_effect> hit_effects = std::vector<Hit_effect>(), Set set_name = Set::none,
           std::vector<Use_effect> use_effects = std::vector<Use_effect>())
        : name(std::move(name))
        , attributes(attributes)
        , special_stats(special_stats)
        , swing_speed(swing_speed)
        , min_damage(min_damage)
        , max_damage(max_damage)
        , weapon_socket(weapon_socket)
        , type(weapon_type)
        , hit_effects(std::move(hit_effects))
        , set_name(set_name)
        , use_effects(std::move(use_effects)){};
```

## Buffs and Gems

```
Buff(std::string name, Attributes attributes, Special_stats special_stats, double bonus_damage = 0,
         std::vector<Hit_effect> hit_effects = std::vector<Hit_effect>(),
         std::vector<Use_effect> use_effects = std::vector<Use_effect>())
        : name(std::move(name))
        , attributes(attributes)
        , special_stats(special_stats)
        , bonus_damage(bonus_damage)
        , hit_effects(std::move(hit_effects))
        , use_effects(std::move(use_effects)){};
```
