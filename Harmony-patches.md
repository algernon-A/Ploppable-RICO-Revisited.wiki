Ploppable RICO Revisited currently uses [Harmony 2.0](https://github.com/pardeike/Harmony) (via boformer's [CitiesHarmony](https://github.com/boformer/CitiesHarmony)) to deploy the following patches:

# BuildingInfo
### BuildingInfo.InitializePrefab

Thee patches are applied to this method: A **Prefix**, a **Transpiler**, and a **Postfix**.

The **Prefix** patch has high priority and **never preempts** the original method (it always returns **true** from the Prefix method).  This patch handles the setup of Ploppable RICO prefabs (including assigning of correct AIs and ItemClasses prior to initialisaton) and is critical to the operation of the mod.

It should generally be allowed to run before any other Prefix patches in order to ensure that Ploppable RICO prefabs are correctly set up before being manipulated by other mods; otherwise, actions by other mods may be overridden, and/or mods may not correctly identify which prefabs they should apply to (especially where prefab AIs and ItemClasses are changed by this mod, which is quite common).

The **Transpiler** patch has standard priority and removes two conditional checks from the base method which would otherwise block Ploppable RICO buildings from being initialised; these are the checks for "Private building cannot have manual placement style" and "Private building cannot include roads or other net types".

Obviously, all Ploppable RICO buildings with non-Dummy AI are assigned private building AIs, and so can't be initialised with these checks in place.

These checks are still performed for all non-Ploppable RICO prefabs by the Prefix patch (a 1:1 replacement for the checks removed by the Transpiler); buildings failing those checks will still throw the relevant PrefabException.

The **Postfix** patch simply checks that the prefab has successfully completed initialisation (e.g. a PrefabException hasn't been thrown due to a bad asset or a missing dependency).  Prefabs that don't successfully complete are removed from Ploppable RICO Revisited's prefab lists upon completion of level loading.

# BuildingTool
### BuildingTool.CreateBuilding
_ref BuildingInfo info, Vector3 position, float angle, int relocating, bool needMoney, bool fixedHeight_

This is a **Postfix** patch with standard priority.  This patch implements the [Instantly plop growable buildings (no construction)](https://github.com/algernon-A/Ploppable-RICO-Revisited/wiki/Options-panel:-growable-options#instantly-plop-growable-buildings-no-construction) and the [Make all plopped growables historical](https://github.com/algernon-A/Ploppable-RICO-Revisited/wiki/Options-panel:-growable-options#make-all-plopped-growables-historical) functions.

# PrivateBuildingAI
### PrivateBuildingAI.BuildingLoaded
_ushort buildingID, ref Building data, uint version_

This is a **Prefix** patch with standard priority, that **may or may not preempt** the original method (can return either **true or false** from the Prefix method).
* The original method is preempted (the Prefix returns **false**) if this building's prefab has an active Ploppable RICO Revisited setting, in which case the mod handles the post-loading setup for that building (in place of the original method).
* Otherwise, the Prefix returns **true** (and excution flow continues on to the original method).

It is always applied when the mod is running.

This patch ensures that the building level, household counts, visit counts, and workplace counts of all existing building intances match the current RICO settings for that prefab, and all existing problem notifications are cleared.

This is necessary to ensure that all buildings function correctly when RICO (and hence prefab) settings are changed after buildings have been placed (this can include service and subservice changes as well - other modders should not assume that buildings governed by this mod will always retain the same m_class).

# BuildingTool
### BuildingTool.IsImportantBuilding
_BuildingInfo info, ref Building building_

This is a **Prefix** patch with standard priority, that **may or may not preempt** the original method (can return either **true or false** from the Prefix method).
* The original method is preempted (the Prefix returns **false** with the original result set to true) if info.m_buildingAI is a Ploppable RICO AI.
* Otherwise, the Prefix returns **true** (and excution flow continues on to the original method).

It is always applied when the mod is running and ensures that Ploppable RICO buildings aren't 'trivially' destroyed or replaced (auto-demolished, auto-bulldozed, upgraded, etc.).

# UnlockingPanel
### UnlockingPanel.RefreshMonumentsPanel

This is a **Prefix** patch with standard priority that **preempts** the original method (returns **false** from the Prefix method); however, it calls the (unaltered) original method directly from within the patch.

This patch simply calls the original method within an exception catcher, in order to prevent the game crash (hang) that occurs when no valid monument buildings are found during game load (either because they've been converted to RICO buildings with this mod, skipped via the Loading Screen Mod's prefab skipping feature, or both).