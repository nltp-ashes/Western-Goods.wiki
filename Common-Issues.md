# Overview

This document lists issues that users frequently run into, and for which solutions are well-known. 

Mind you, issues listed in this document only list user-mistakes. Real issues should be reported to [this page](https://github.com/nltp-ashes/Western-Goods/issues).

Thanks to **@lvutner** (formerly LVutner#5199) from whom I stole this template.

---

# **Issue #1**
```
FATAL ERROR

[error]Expression : m_pItemDataVector->end()==t_it
[error]Function : CXML_IdToIndex<class
[error]CPhraseDialog>::InitInternal
[error]File : C:\anomaly_src\xraymonolith\src\xrServerEntities\xml_str_id_loader.h
[error]Line : 185
[error]Description : duplicate item id
[error]Arguments : western_goods_trader_meet

stack trace : 
```
**Description:**
> You have stacked up too many versions of the Anomaly Modded Exes, and DXML's code was duplicated.

**Solution:**
> 1. Open your gamefiles, and navigate to `gamedata/scripts/`;
> 2. Delete `_g.script`;
> 3. In the future, when updating [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes), do not keep files from the previous version, and delete them before updating.

---

# **Issue #2**
```
FATAL ERROR

[error]Expression : no_assert
[error]Function : CXML_IdToIndex<class CCharacterInfo>::GetById
[error]File : c:\xray\xray-monolith\src\xrserverentities\xml_str_id_loader.h
[error]Line : 114
[error]Description : item not found, id
[error]Arguments : stalker_western_goods_trader

stack trace:
```
**Description:**
> You did not install DXML (a tool contained in [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes)), one of the per-requisites of the addon.

**Solution:**
> 1. Download the latest version of [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes);
> 2. Install them using your favorite mod manager;
> 3. If the issue persists, see *[ISSUE #5](#issue-5)* and/or *[ISSUE #6](#issue-6)*.

---

# **Issue #3**
```
Expression    : <no expression>
Function      : CInifile::Load::<lambda_f63366a1e4d3e064d01cfd5f7697b18a>::()::<lambda_8ff847804b34679ea0a148a1fcb21e5d>::operator ()
File          : Xr_ini.cpp
Line          : 366
Description   : fatal error
Arguments     : Duplicate section 'stalker_jupiter_informant_squad' wasn't marked as an override.
```
**Description:**
> You have installed two versions of Western Goods on top of each others.  
> Updates come in the form of full repacks, so this should not be done.

**Solution:**
> 1. Perform a clean reinstall of the addon.

---

# **Issue #4**
```
FATAL ERROR

[error]Expression : <no expression>
[error]Function : CScriptEngine::lua_pcall_failed
[error]File : ..\xrServerEntities\script_engine.cpp
[error]Line : 204
[error]Description : fatal error
[error]Arguments : LUA error: ...\scripts\items_western_goods.script:364: attempt to call field 'get_real_community' (a nil value)

stack trace:
```
**Description:**
> This issue was permanently mitigated. If you're still getting it, update to a newer version of Western Goods.

**Solution:**
> 1. Get a copy of that script from [this repository](https://raw.githubusercontent.com/ahuyn/anomaly-dependencies/master/trader_autoinject/gamedata/scripts/trader_autoinject.script);
> 2. Install it as a separate mod, and enable it last in your mod-list.

---

# **Issue #5**
```
"I don't need to reinstall Anomaly's Modded Exes, I already have the latest version."
```
**Description:**
> You probably think you are smarter than the rest of us, thus allowing you to make that claim without actually checking.

**Solution:**
> 1. The last 10 people that told me that, had in fact, an outdated version of the Modded Exes;
> 2. Proceed to *[ISSUE #2](#issue-2)* and/or *[ISSUE #6](#issue-6)*.

---

# **Issue #6**
```
"I reinstalled Anomaly's Modded Exes like I was told to, but I'm still getting an error."
```
**Description:**
> You've probably somehow installed an old version of [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes), or you're not installing it correctly at all.

**Solution:**
> 1. Make sure you installed [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes) archive you just downloaded, and not an old archive with the same name you had lying around on your PC;
> 2. Reinstall [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes);
> 3. If the issue persists, reinstall [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes);
> 4. If you're still getting an error, reinstall [Anomaly's Modded Exes](https://github.com/themrdemonized/STALKER-Anomaly-modded-exes);
> 5. If it still doesn't work, you may not be suited for using addons. Stick with vanilla Anomaly please.

---

# **Issue #7**
```
FATAL ERROR
 
[error]Expression    : <no expression>
[error]Function      : CInifile::Load::<lambda_b21972fd654150f2564380962c2860ba>::()::<lambda_eda6dbb4f550d9cbcae19308e6dd43d8>::operator ()
[error]File          : D:\a\xray-monolith\xray-monolith\src\xrCore\Xr_ini.cpp
[error]Line          : 371
[error]Description   : fatal error
[error]Arguments     : Duplicate section 'wg_sprite_can' wasn't marked as an override.
 
Override section by prefixing it with '!' (![wg_sprite_can]) or give it a unique name.
 
Check this file and its DLTX mods:
"d:/stalker anomaly\gamedata\configs\items\items\animations_settings.ltx",
file with section "mod_animations_settings_western_goods.ltx",
file with duplicate "mod_animations_settings_western_goods_drinks.ltx"
 

stack trace:

! [LUA]  0 : [C  ] ini_file
! [LUA]  1 : [main] d:/stalker anomaly\gamedata\scripts\ssfx_weapons_dof.script(49) : 
! [LUA]  2 : [C  ] __index
! [LUA]  3 : [Lua] d:/stalker anomaly\gamedata\scripts\axr_main.script(317) : on_game_start
! [LUA]  4 : [Lua] d:/stalker anomaly\gamedata\scripts_g.script(82) : 
```
**Description:**
> You are using [FDDA Enhanced Food Animations](https://www.moddb.com/mods/stalker-anomaly/addons/fdda-enhanced-animations-food-n-drinks)'s patch for WG. The problem is this patch is outdated and should not be used anymore.

**Solution:**
> 1. Reinstall FDDA Enhanced Food Animations without the WG patch it comes with.