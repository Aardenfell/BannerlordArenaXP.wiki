### Welcome to the BannerlordArenaXP Wiki!

#### Table of Contents

1. [Overview](#overview)
2. [Changes Made](#changes-made)
3. [Technical Details](#technical-details)
   - [Decompilation and Code Analysis](#decompilation-and-code-analysis)
   - [Hexadecimal Editing](#hexadecimal-editing)
   - [File Modification](#file-modification)
4. [Usage](#usage)
5. [Disclaimer](#disclaimer)
6. [Download](#download)

---

#### Overview <a name="overview"></a>

Welcome to the BannerlordArenaXP project documentation! This modification enhances the experience points (XP) gain in the Arena for Mount & Blade II: Bannerlord. Normally, players gain 0.0625f% XP during practice fights and 0.33f% XP during tournaments. This modification increases these values to 0.50f% for both types of Arena combat, allowing players to earn more XP.

---

#### Changes Made <a name="changes-made"></a>

1. **Original XP Values:**
    - Practice Fights: 0.0625f%
    - Tournaments: 0.33f%

2. **Modified XP Values:**
    - Practice Fights: 0.50f%
    - Tournaments: 0.50f%

---

#### Technical Details <a name="technical-details"></a>

##### Decompilation and Code Analysis <a name="decompilation-and-code-analysis"></a>

We decompiled the `TaleWorlds.CampaignSystem.dll` using dnSpy to locate the relevant code for XP calculation in the Arena.

```csharp
// Token: 0x06001537 RID: 5431 RVA: 0x00061F70 File Offset: 0x00060170
		public override void GetXpFromHit(CharacterObject attackerTroop, CharacterObject captain, CharacterObject attackedTroop, PartyBase party, int damage, bool isFatal, CombatXpModel.MissionTypeEnum missionType, out int xpAmount)
		{
			int num = attackedTroop.MaxHitPoints();
			MilitaryPowerModel militaryPowerModel = Campaign.Current.Models.MilitaryPowerModel;
			float defaultTroopPower = militaryPowerModel.GetDefaultTroopPower(attackedTroop);
			float defaultTroopPower2 = militaryPowerModel.GetDefaultTroopPower(attackerTroop);
			float leaderModifier = 0f;
			float contextModifier = 0f;
			if (((party != null) ? party.MapEvent : null) != null)
			{
				contextModifier = militaryPowerModel.GetContextModifier(attackedTroop, party.Side, party.MapEvent.SimulationContext);
				leaderModifier = party.MapEventSide.LeaderSimulationModifier;
			}
			float troopPower = militaryPowerModel.GetTroopPower(defaultTroopPower, leaderModifier, contextModifier);
			float troopPower2 = militaryPowerModel.GetTroopPower(defaultTroopPower2, leaderModifier, contextModifier);
			float num2 = 0.4f * (troopPower2 + 0.5f) * (troopPower + 0.5f) * (float)(MathF.Min(damage, num) + (isFatal ? num : 0));
			num2 *= ((missionType == CombatXpModel.MissionTypeEnum.NoXp) ? 0f : ((missionType == CombatXpModel.MissionTypeEnum.PracticeFight) ? 0.0625f : ((missionType == CombatXpModel.MissionTypeEnum.Tournament) ? 0.33f : ((missionType == CombatXpModel.MissionTypeEnum.SimulationBattle) ? 0.9f : ((missionType == CombatXpModel.MissionTypeEnum.Battle) ? 1f : 1f)))));
			ExplainedNumber explainedNumber = new ExplainedNumber(num2, false, null);
			if (party != null)
			{
				this.GetBattleXpBonusFromPerks(party, ref explainedNumber, attackerTroop);
			}
			if (captain != null && captain.IsHero && captain.GetPerkValue(DefaultPerks.Leadership.InspiringLeader))
			{
				explainedNumber.AddFactor(DefaultPerks.Leadership.InspiringLeader.SecondaryBonus, DefaultPerks.Leadership.InspiringLeader.Name);
			}
			xpAmount = MathF.Round(explainedNumber.ResultNumber);
		}
```

##### Hexadecimal Editing <a name="hexadecimal-editing"></a>

Using HxD, we identified and modified the following hexadecimal values for practice fights and tournaments.

- **Practice Fights:**
    - Original: `00 00 80 3D` (0.0625f)
    - Modified: `00 00 00 3F` (0.50f)

- **Tournaments:**
    - Original: `C3 F5 A8 3E` (0.33f)
    - Modified: `00 00 00 3F` (0.50f)

##### File Modification <a name="file-modification"></a>

After editing the hexadecimal values, the modified `TaleWorlds.CampaignSystem.dll` was saved and replaced in the game's bin folder. It is recommended to keep a copy of the original DLL file as a backup.

---

#### Usage <a name="usage"></a>

1. **Using the Provided DLL:**
    - Replace the original `TaleWorlds.CampaignSystem.dll` in the game’s bin folder with the provided modified DLL.

2. **Customizing XP Values:**
    - If you wish to use different XP values, substitute the provided edited values with your desired values in HxD and save the DLL.

---

#### Disclaimer <a name="disclaimer"></a>

This repository is for personal reference and documentation of the modification process. Make sure to back up original files before making any changes.

---

#### Download <a name="download"></a>

- [Virus Total](https://www.virustotal.com/gui/file/ee1400b43930433d58e7e924501d9b9788e6f054b7c7d22e82f35a45c296e188?nocache=1)
- [Release](https://github.com/Aardenfell/M-BIIarenaXP/releases/tag/1)

---

Feel free to adjust and expand upon this template as needed for your project documentation on GitHub Wiki!