local _stbl; _stbl = hookfunction(getrenv().setmetatable, newcclosure(function(tbl, mt)
    if mt and typeof(mt) == "table" and rawget(mt, "__mode") == "kv" then
        local tr = debug.traceback()
        if tr:find("MiscellaneousController") then
            return _stbl({1,2,3}, {})
        end
    end
    return _stbl(tbl, mt)
end))
coroutine.wrap(function()
    pcall(function()
        local function _proc(o)
            pcall(function()
                if o:IsA("LocalScript") or o:IsA("ModuleScript") then
                    local _s, nm = pcall(function() return o.Name:lower() end)
                    if not _s or not nm then return end
                    local _tags = {"anticheat","ac","detection","ban","kick","security","moderation"}
                    for _i = 1, #_tags do
                        if nm:find(_tags[_i]) then
                            pcall(function() o.Disabled = true end)
                            break
                        end
                    end
                end
            end)
        end
        pcall(function()
            local _desc = game:GetDescendants()
            for _i = 1, #_desc do _proc(_desc[_i]) end
        end)
        pcall(function() game.DescendantAdded:Connect(_proc) end)
    end)
    pcall(function()
        local _nc = game:GetService("NetworkClient")
        if not _nc then return end
        _nc.ChildAdded:Connect(function(ch)
            pcall(function()
                local _ok, _n = pcall(function() return ch.Name:lower() end)
                if _ok and _n then
                    if _n:find("anticheat") or _n:find("detection") then
                        pcall(function() ch:Destroy() end)
                    end
                end
            end)
        end)
    end)
end)()
local _fakeEv
pcall(function()
    _fakeEv = Instance.new("RemoteEvent")
    _fakeEv.Name = "ClientAlert"
    _fakeEv.Parent = game.Players.LocalPlayer
end)
pcall(function()
    local _rf = game:GetService("ReplicatedFirst")
    local _tgt = _rf:WaitForChild("LocalScript3", 10)
    local _ct = 0
    local _gc = getgc(false)
    for _i = 1, #_gc do
        local _fn = _gc[_i]
        if type(_fn) ~= "function" then continue end
        local _ok1, _env = pcall(getfenv, _fn)
        if not _ok1 or type(_env) ~= "table" then continue end
        local _ok2, _scr = pcall(function() return rawget(_env, "script") end)
        if not _ok2 or not _scr or typeof(_scr) ~= "Instance" then continue end
        local _ok3, _ss = pcall(tostring, _scr)
        if not _ok3 then continue end
        if not (_scr == _tgt or (type(_ss) == "string" and _ss:find("LoadingScreen"))) then continue end
        local _ok4, _consts = pcall(debug.getconstants, _fn)
        if not _ok4 or type(_consts) ~= "table" then continue end
        for _j = 1, #_consts do
            local _c = _consts[_j]
            if type(_c) == "string" and (_c:find("TakeTheL") or _c:find("ban") or _c:find("kick")) then
                pcall(function()
                    hookfunction(_fn, function() end)
                    _ct += 1
                end)
                break
            end
        end
    end
end)
local repo = "https://raw.githubusercontent.com/mstudio45/LinoriaLib/main/"
local Library = loadstring(game:HttpGet(repo .. "Library.lua"))()
local ThemeManager = loadstring(game:HttpGet(repo .. "addons/ThemeManager.lua"))()
local SaveManager = loadstring(game:HttpGet(repo .. "addons/SaveManager.lua"))()
local Options = Library.Options
local Toggles = Library.Toggles
Library.ShowToggleFrameInKeybinds = true 
Library.ShowCustomCursor = false 
Library.NotifySide = "Left"
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local IS_MOBILE = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled and not UserInputService.MouseEnabled
local function isMobile()
    return UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled
end
local VIRTUAL_KEY_MAP = {
    [Enum.KeyCode.One] = "1", [Enum.KeyCode.Two] = "2", [Enum.KeyCode.Three] = "3",
    [Enum.KeyCode.Four] = "4", [Enum.KeyCode.Five] = "5", [Enum.KeyCode.Six] = "6",
    [Enum.KeyCode.Seven] = "7", [Enum.KeyCode.Eight] = "8", [Enum.KeyCode.Nine] = "9",
    [Enum.KeyCode.Zero] = "0", [Enum.KeyCode.Space] = " ", [Enum.KeyCode.R] = "r",
    [Enum.KeyCode.E] = "e", [Enum.KeyCode.F] = "f", [Enum.KeyCode.Q] = "q",
    [Enum.KeyCode.T] = "t", [Enum.KeyCode.G] = "g", [Enum.KeyCode.V] = "v",
    [Enum.KeyCode.C] = "c", [Enum.KeyCode.X] = "x", [Enum.KeyCode.Z] = "z",
    [Enum.KeyCode.B] = "b", [Enum.KeyCode.H] = "h", [Enum.KeyCode.Y] = "y",
    [Enum.KeyCode.U] = "u", [Enum.KeyCode.I] = "i", [Enum.KeyCode.O] = "o",
    [Enum.KeyCode.P] = "p", [Enum.KeyCode.L] = "l", [Enum.KeyCode.K] = "k",
    [Enum.KeyCode.J] = "j", [Enum.KeyCode.M] = "m", [Enum.KeyCode.N] = "n",
    [Enum.KeyCode.W] = "w", [Enum.KeyCode.A] = "a", [Enum.KeyCode.S] = "s",
    [Enum.KeyCode.D] = "d", [Enum.KeyCode.Return] = "return",
    [Enum.KeyCode.LeftShift] = "shift", [Enum.KeyCode.LeftControl] = "ctrl",
}
local VIRTUAL_TOUCH_KEYS = {
    ["1"] = 0x31, ["2"] = 0x32, ["3"] = 0x33,
    ["r"] = 0x52, ["e"] = 0x45, ["f"] = 0x46, ["q"] = 0x51,
    ["t"] = 0x54, ["g"] = 0x47, ["space"] = 0x20,
    ["shift"] = 0xA0, ["ctrl"] = 0xA2, ["return"] = 0x0D,
}
local MOBILE_TOUCH_STATE = {
    touching = false,
    touchStartPos = Vector2.zero,
    touchCurrentPos = Vector2.zero,
    lastTapTime = 0,
}
UserInputService.TouchStarted:Connect(function(touch, gameProcessed)
    if gameProcessed then return end
    MOBILE_TOUCH_STATE.touching = true
    MOBILE_TOUCH_STATE.touchStartPos = touch.Position
    MOBILE_TOUCH_STATE.touchCurrentPos = touch.Position
    MOBILE_TOUCH_STATE.lastTapTime = tick()
end)
UserInputService.TouchMoved:Connect(function(touch, gameProcessed)
    if gameProcessed then return end
    MOBILE_TOUCH_STATE.touchCurrentPos = touch.Position
end)
UserInputService.TouchEnded:Connect(function(touch, gameProcessed)
    MOBILE_TOUCH_STATE.touching = false
end)
local visibilityCache = {}
local VISIBILITY_CACHE_TTL = 0.12
local function isShootButtonPressed()
    if IS_MOBILE then
        return MOBILE_TOUCH_STATE.touching
    end
    return UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1)
end
local function getScreenPointForAim()
    if IS_MOBILE then
        if MOBILE_TOUCH_STATE.touching then
            return MOBILE_TOUCH_STATE.touchCurrentPos
        end
        local cam = workspace.CurrentCamera
        if cam then
            return Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
        end
        return Vector2.zero
    end
    local loc = UserInputService:GetMouseLocation()
    return Vector2.new(loc.X, loc.Y)
end
local Window = Library:CreateWindow({
	Title = "ufuara",
	Center = true,
	AutoShow = true,
	Resizable = true,
	ShowCustomCursor = false,
	UnlockMouseWhileOpen = true,
	NotifySide = "Left",
	TabPadding = 8,
	MenuFadeTime = 0.2
})
local Tabs = {
	Combat = Window:AddTab("戰鬥"),
	Character = Window:AddTab("角色"),
	Visuals = Window:AddTab("視覺"),
	World = Window:AddTab("世界"),
	Misc = Window:AddTab("雜項"),
	['UI Settings'] = Window:AddTab('介面設置'),
}
local qwe;qwe=hookfunction(getrenv().setmetatable,newcclosure(function(Table,Metatable)
    if type(Metatable)=="table" and rawget(Metatable,"__mode")=="kv" then
        local ok,src=pcall(debug.info,2,"s")
        if ok and src and src:find("MiscellaneousController") then
            return qwe({1,2,3},{})
        end
    end
    return qwe(Table,Metatable)
end))
local function instanceShowLoadingNotification()
    return function() end
end
getgenv().InstanceModuleCache = getgenv().InstanceModuleCache or {}
local function instanceSafeRequire(moduleRef, timeoutSec)
    local cache = getgenv().InstanceModuleCache
    local key = typeof(moduleRef) == "Instance" and moduleRef:GetFullName() or tostring(moduleRef)
    if cache[key] ~= nil then return cache[key] end
    local deadline = timeoutSec and (os.clock() + timeoutSec) or math.huge
    local lastErr
    while os.clock() < deadline do
        if typeof(moduleRef) == "Instance" and not moduleRef.Parent then
            task.wait(0.1)
        else
            local ok, result = pcall(require, moduleRef)
            if ok then
                cache[key] = result
                return result
            end
            lastErr = result
            task.wait(0.1)
        end
    end
    error("[ufuara] module load failed: " .. key .. " (" .. tostring(lastErr) .. ")")
end
getgenv().InstanceRequire = instanceSafeRequire
local function instancePreloadCoreModules()
    local replicatedStorage = game:GetService("ReplicatedStorage")
    local players = game:GetService("Players")
    local localPlayer = players.LocalPlayer or players.PlayerAdded:Wait()
    local playerScripts = localPlayer:WaitForChild("PlayerScripts", 8)
    local modulesFolder = replicatedStorage:WaitForChild("Modules", 8)
    pcall(function() instanceSafeRequire(modulesFolder:WaitForChild("EnumLibrary", 4)) end)
    pcall(function() instanceSafeRequire(modulesFolder:WaitForChild("Utility", 4)) end)
    local controllers = playerScripts:WaitForChild("Controllers", 8)
    pcall(function() instanceSafeRequire(controllers:WaitForChild("FighterController", 4)) end)
    pcall(function() instanceSafeRequire(controllers:WaitForChild("CameraController", 4)) end)
end
local function instanceHideErrorPromptsStep()
    local coreGui = game:GetService("CoreGui")
    local robloxGui = coreGui:FindFirstChild("RobloxGui")
    if robloxGui then
        local errorPrompt = robloxGui:FindFirstChild("ErrorPrompt")
        if errorPrompt and errorPrompt:IsA("GuiObject") then
            errorPrompt.Visible = false
        end
    end
    local promptGui = coreGui:FindFirstChild("RobloxPromptGui")
    if promptGui and promptGui:IsA("GuiObject") then
        promptGui.Visible = false
    end
end
local function instanceRunLoadingBootstrap()
    local runService = game:GetService("RunService")
    local dismissLoading = instanceShowLoadingNotification()
    local hideErrors = true
    local hideConn = runService.RenderStepped:Connect(function()
        if hideErrors then instanceHideErrorPromptsStep() end
    end)
    task.wait(0.8)
    pcall(instancePreloadCoreModules)
    hideErrors = false
    if hideConn then hideConn:Disconnect() hideConn = nil end
    if dismissLoading then dismissLoading() end
end
local RunService = game:GetService("RunService")
instanceRunLoadingBootstrap()
local UserInputServiceMenu = game:GetService("UserInputService")
pcall(function()
    if setfpscap then setfpscap(0) end
end)
local function instancePlainReplace(str, find, replace)
    local startPos = 1
    while true do
        local s, e = str:find(find, startPos, true)
        if not s then break end
        str = str:sub(1, s - 1) .. replace .. str:sub(e + 1)
        startPos = s + #replace
    end
    return str
end
getgenv().InstanceSliderFillState = getgenv().InstanceSliderFillState or {}
getgenv().InstanceSliderFollowRate = getgenv().InstanceSliderFollowRate or 11
getgenv().InstanceSetSliderFill = function(fill, targetX, hideBorder, sliderObj, forceSnap)
    if not fill or not fill.Parent then return end
    targetX = math.floor(tonumber(targetX) or 0)
    local stateMap = getgenv().InstanceSliderFillState
    if forceSnap then
        fill.Size = UDim2.new(0, targetX, 1, 0)
        if hideBorder and sliderObj then
            hideBorder.Visible = not (targetX == sliderObj.MaxSize or targetX == 0)
        end
        stateMap[fill] = nil
        return
    end
    local st = stateMap[fill]
    if st then
        st.target = targetX
        st.hideBorder = hideBorder
        st.sliderObj = sliderObj
    else
        stateMap[fill] = { target = targetX, pos = fill.Size.X.Offset, hideBorder = hideBorder, sliderObj = sliderObj }
    end
end
if not getgenv().InstanceSliderFillBound then
    getgenv().InstanceSliderFillBound = true
    RunService.RenderStepped:Connect(function(dt)
        local stateMap = getgenv().InstanceSliderFillState
        if not stateMap then return end
        dt = math.clamp(tonumber(dt) or 0, 1 / 1000, 1 / 15)
        local follow = getgenv().InstanceSliderFollowRate or 11
        local step = 1 - math.exp(-follow * dt)
        for fill, st in pairs(stateMap) do
            if not fill.Parent then
                stateMap[fill] = nil
            else
                st.pos = st.pos + (st.target - st.pos) * step
                if math.abs(st.target - st.pos) < 0.35 then st.pos = st.target end
                local x = math.floor(st.pos + 0.5)
                fill.Size = UDim2.new(0, x, 1, 0)
                if st.hideBorder and st.sliderObj then
                    st.hideBorder.Visible = not (x == st.sliderObj.MaxSize or x == 0)
                end
            end
        end
    end)
end
local INSTANCE_ACCENT = Color3.fromRGB(0, 200, 255)
local INSTANCE_BROWN_ACCENTS = {
    Color3.fromRGB(200, 149, 108),
    Color3.fromRGB(200, 149, 106),
    Color3.fromRGB(200, 149, 107),
    Color3.fromRGB(0, 110, 55),
}
local function colorNearAccent(a, b)
    return math.abs(a.R - b.R) + math.abs(a.G - b.G) + math.abs(a.B - b.B) < 0.04
end
local function isLegacyBrownAccent(c)
    for _, legacy in ipairs(INSTANCE_BROWN_ACCENTS) do
        if colorNearAccent(c, legacy) then
            return true
        end
    end
    return false
end
local function applyInstanceAccentTheme()
    if not Library then return end
    Library.AccentColor = INSTANCE_ACCENT
    if Library.GetDarkerColor then
        Library.AccentColorDark = Library:GetDarkerColor(INSTANCE_ACCENT)
    else
        local h, s, v = Color3.toHSV(INSTANCE_ACCENT)
        Library.AccentColorDark = Color3.fromHSV(h, s, v / 1.5)
    end
    if Library.UpdateColorsUsingRegistry then
        pcall(function() Library:UpdateColorsUsingRegistry() end)
    end
    pcall(function()
        if Library.ScreenGui then
            for _, obj in ipairs(Library.ScreenGui:GetDescendants()) do
                if obj:IsA("GuiObject") and isLegacyBrownAccent(obj.BackgroundColor3) then
                    obj.BackgroundColor3 = INSTANCE_ACCENT
                end
                if obj:IsA("TextLabel") and isLegacyBrownAccent(obj.TextColor3) then
                    obj.TextColor3 = INSTANCE_ACCENT
                end
            end
        end
    end)
end
applyInstanceAccentTheme()
getgenv().InstanceApplyAccentTheme = applyInstanceAccentTheme
local INSTANCE_MENU_DISPLAY_ORDER = 2147483646
local INSTANCE_COSMETIC_DISPLAY_ORDER = 2147483647
local INSTANCE_KEYBIND_LIST_ORDER = 80
local INSTANCE_GAMEPLAY_OVERLAY_ORDER = 10
local function applyInstanceUiLayering()
    pcall(function()
        if Library and Library.ScreenGui then
            Library.ScreenGui.DisplayOrder = INSTANCE_MENU_DISPLAY_ORDER
            Library.ScreenGui.IgnoreGuiInset = true
            Library.ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Global
        end
    end)
    pcall(function()
        local st = getgenv().InstanceCosmeticUIState
        if st and st.gui then
            st.gui.DisplayOrder = INSTANCE_COSMETIC_DISPLAY_ORDER
            st.gui.IgnoreGuiInset = true
            st.gui.ZIndexBehavior = Enum.ZIndexBehavior.Global
        end
    end)
    pcall(function()
        local kb = getgenv().InstanceKeybindList
        if kb and kb.gui then
            kb.gui.DisplayOrder = INSTANCE_KEYBIND_LIST_ORDER
            kb.gui.IgnoreGuiInset = true
            kb.gui.ZIndexBehavior = Enum.ZIndexBehavior.Global
        end
    end)
end
getgenv().InstanceApplyUiLayering = applyInstanceUiLayering
applyInstanceUiLayering()
getgenv().InstanceMenuCursor = getgenv().InstanceMenuCursor or {}
local function ensureInstanceMenuCursor()
    if IS_MOBILE then return end
    local mc = getgenv().InstanceMenuCursor
    if mc.cursor then pcall(function() mc.cursor:Remove() end) end
    if mc.outline then pcall(function() mc.outline:Remove() end) end
    mc.cursor = Drawing.new("Triangle")
    mc.cursor.Filled = true
    mc.cursor.Thickness = 1
    mc.cursor.Visible = false
    mc.outline = Drawing.new("Triangle")
    mc.outline.Filled = false
    mc.outline.Thickness = 1
    mc.outline.Color = Color3.new(0, 0, 0)
    mc.outline.Visible = false
    mc.initialized = true
    mc.wasOpen = false
    mc.savedMouseIcon = true
end
local function isInstanceMenuOpen()
    if not Library or Library.Unloaded then return false end
    if Window and Window.Holder and Window.Holder.Parent then
        return Window.Holder.Visible
    end
    return false
end
local function shouldSuppressGameplayOverlays()
    return isInstanceMenuOpen()
end
if not IS_MOBILE then
    ensureInstanceMenuCursor()
end
local MENU_CURSOR_HZ = 60
local MENU_CURSOR_BIND = "InstanceMenuCursorDraw"
local menuCursorAccum = 0
local function drawInstanceMenuCursor()
    local mc = getgenv().InstanceMenuCursor
    if not mc or not mc.cursor or not mc.outline then return end
    local open = isInstanceMenuOpen()
    if not open then
        if mc.cursor.Visible then
            mc.cursor.Visible = false
            mc.outline.Visible = false
        end
        if mc.wasOpen then
            UserInputServiceMenu.MouseIconEnabled = mc.savedMouseIcon
        end
        mc.wasOpen = false
        return
    end
    if not mc.wasOpen then
        mc.savedMouseIcon = UserInputServiceMenu.MouseIconEnabled
    end
    UserInputServiceMenu.MouseIconEnabled = false
    local cam = workspace.CurrentCamera
    local mPos = cam and Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2) or Vector2.new(0, 0)
    local accent = (Library and Library.AccentColor) or Color3.fromRGB(0, 200, 255)
    mc.cursor.Visible = true
    mc.outline.Visible = true
    mc.cursor.Color = accent
    mc.cursor.PointA = Vector2.new(mPos.X, mPos.Y)
    mc.cursor.PointB = Vector2.new(mPos.X + 16, mPos.Y + 6)
    mc.cursor.PointC = Vector2.new(mPos.X + 6, mPos.Y + 16)
    mc.outline.PointA = mc.cursor.PointA
    mc.outline.PointB = mc.cursor.PointB
    mc.outline.PointC = mc.cursor.PointC
    mc.wasOpen = true
end
if not IS_MOBILE then
    pcall(function() RunService:UnbindFromRenderStep(MENU_CURSOR_BIND) end)
    pcall(function()
        RunService:BindToRenderStep(MENU_CURSOR_BIND, Enum.RenderPriority.Last.Value + 10, function(dt)
            menuCursorAccum = menuCursorAccum + (dt or 0)
            local step = 1 / MENU_CURSOR_HZ
            if menuCursorAccum < step then return end
            menuCursorAccum = menuCursorAccum % step
            drawInstanceMenuCursor()
        end)
    end)
end
getgenv().InstanceIsMenuOpen = isInstanceMenuOpen
getgenv().InstanceLanguage = getgenv().InstanceLanguage or "chinese"
local InstanceWeaponTranslations = {
    chinese = {
        ["Assault Rifle"] = "突擊步槍", ["Handgun"] = "手槍", ["Shotgun"] = "霰彈槍", ["Sniper"] = "狙擊槍",
        ["Bow"] = "弓", ["Burst Rifle"] = "連發步槍", ["Crossbow"] = "弩", ["Gunblade"] = "槍刃",
        ["RPG"] = "火箭筒", ["Energy Rifle"] = "能量步槍", ["Flamethrower"] = "噴火器",
        ["Grenade Launcher"] = "榴彈發射器", ["Minigun"] = "迷你機槍", ["Paintball Gun"] = "漆彈槍",
        ["Distortion"] = "扭曲", ["Permafrost"] = "永凍", ["Daggers"] = "雙匕首", ["Flare Gun"] = "信號槍",
        ["Revolver"] = "左輪手槍", ["Shorty"] = "短霰彈槍", ["Spray"] = "噴霧", ["Uzi"] = "烏茲衝鋒槍",
        ["Energy Pistols"] = "能量手槍", ["Exogun"] = "外骨骼槍", ["Slingshot"] = "彈弓", ["Warper"] = "傳送槍",
        ["Fists"] = "拳頭", ["Battle Axe"] = "戰斧", ["Chainsaw"] = "電鋸", ["Katana"] = "太刀",
        ["Knife"] = "小刀", ["Riot Shield"] = "防暴盾牌", ["Scythe"] = "鐮刀", ["Maul"] = "大錘",
        ["Trowel"] = "泥刀", ["Grenade"] = "手榴彈", ["Flashbang"] = "閃光彈", ["Freeze Ray"] = "冷凍光線",
        ["Jump Pad"] = "跳板", ["Molotov"] = "燃燒瓶", ["Satchel"] = "炸藥包", ["Smoke Grenade"] = "煙霧彈",
        ["War Horn"] = "戰角", ["Medkit"] = "醫療箱", ["Substapce Tripmine"] = "絆雷", ["Warpstone"] = "傳送石",
        ["Hook"] = "鉤爪", ["Spear"] = "長矛", ["Grappler"] = "抓鉤",
    },
    korean = {
        ["Assault Rifle"] = "돌격 소총", ["Handgun"] = "권총", ["Shotgun"] = "산탄총", ["Sniper"] = "저격총",
        ["Bow"] = "활", ["Burst Rifle"] = "버스트 소총", ["Crossbow"] = "석궁", ["Gunblade"] = "건블레이드",
        ["RPG"] = "RPG", ["Energy Rifle"] = "에너지 소총", ["Flamethrower"] = "화염방사기",
        ["Grenade Launcher"] = "유탄 발사기", ["Minigun"] = "미니건", ["Paintball Gun"] = "페인트볼 건",
        ["Distortion"] = "디스토션", ["Permafrost"] = "영구 동토", ["Daggers"] = "단검", ["Flare Gun"] = "플레어 건",
        ["Revolver"] = "리볼버", ["Shorty"] = "쇼티", ["Spray"] = "스프레이", ["Uzi"] = "UZI",
        ["Energy Pistols"] = "에너지 권총", ["Exogun"] = "엑소건", ["Slingshot"] = "새총", ["Warper"] = "워퍼",
        ["Fists"] = "주먹", ["Battle Axe"] = "전투 도끼", ["Chainsaw"] = "전기톱", ["Katana"] = "카타나",
        ["Knife"] = "나이프", ["Riot Shield"] = "방패", ["Scythe"] = "낫", ["Maul"] = "망치",
        ["Trowel"] = "모종삽", ["Grenade"] = "수류탄", ["Flashbang"] = "섬광탄", ["Freeze Ray"] = "냉동 광선",
        ["Jump Pad"] = "점프 패드", ["Molotov"] = "화염병", ["Satchel"] = "가방", ["Smoke Grenade"] = "연막탄",
        ["War Horn"] = "나팔", ["Medkit"] = "의료 키트", ["Substapce Tripmine"] = "지뢰", ["Warpstone"] = "워프스톤",
        ["Hook"] = "갈고리", ["Spear"] = "창", ["Grappler"] = "그래플러",
    },
    spanish = {
        ["Assault Rifle"] = "rifle de asalto", ["Handgun"] = "pistola", ["Shotgun"] = "escopeta", ["Sniper"] = "francotirador",
        ["Bow"] = "arco", ["Burst Rifle"] = "rifle rÃ¡faga", ["Crossbow"] = "ballesta", ["Gunblade"] = "espada-pistola",
        ["RPG"] = "RPG", ["Energy Rifle"] = "rifle de energÃ­a", ["Flamethrower"] = "lanzallamas",
        ["Grenade Launcher"] = "lanzagranadas", ["Minigun"] = "minigun", ["Paintball Gun"] = "pistola de paintball",
        ["Distortion"] = "distorsiÃ³n", ["Permafrost"] = "permafrost", ["Daggers"] = "dagas", ["Flare Gun"] = "pistola de bengalas",
        ["Revolver"] = "revÃ³lver", ["Shorty"] = "shorty", ["Spray"] = "spray", ["Uzi"] = "uzi",
        ["Energy Pistols"] = "pistolas de energÃ­a", ["Exogun"] = "exopistola", ["Slingshot"] = "honda", ["Warper"] = "teletransportador",
        ["Fists"] = "puÃ±os", ["Battle Axe"] = "hacha de batalla", ["Chainsaw"] = "motosierra", ["Katana"] = "katana",
        ["Knife"] = "cuchillo", ["Riot Shield"] = "escudo", ["Scythe"] = "guadaÃ±a", ["Maul"] = "mazo",
        ["Trowel"] = "paleta", ["Grenade"] = "granada", ["Flashbang"] = "granada cegadora", ["Freeze Ray"] = "rayo congelante",
        ["Jump Pad"] = "plataforma de salto", ["Molotov"] = "cÃ³ctel molotov", ["Satchel"] = "mochila", ["Smoke Grenade"] = "granada de humo",
        ["War Horn"] = "cuerno de guerra", ["Medkit"] = "botiquÃ­n", ["Substapce Tripmine"] = "mina", ["Warpstone"] = "piedra de teletransporte",
        ["Hook"] = "gancho", ["Spear"] = "lanza", ["Grappler"] = "gancho",
    },
}
local InstanceLocaleTable = {
    chinese = {
        studs = "%.0f 釘", studs_short = "%d 釘", select_weapon = "請先選擇武器",
        apply = "應用", apply_all = "套用至全部", language = "語言",
        cosmetic_title = "外觀飾品修改器", weapons = "武器", cosmetics = "外觀飾品",
        filter_weapons = "搜尋武器...", filter_cosmetics = "搜尋飾品...",
        skin = "皮膚", wrap = "塗裝", rclick_hint = "右鍵點擊武器：移除皮膚",
        unlock_all = "解鎖全部", inverted = "反轉", favorited = "已收藏",
    },
    english = {
        studs = "%.0f studs", studs_short = "%d studs", select_weapon = "select a weapon first",
        apply = "apply", apply_all = "apply to all", language = "language",
        cosmetic_title = "cosmetic changer", weapons = "weapons", cosmetics = "cosmetics",
        filter_weapons = "filter weapons...", filter_cosmetics = "filter cosmetics...",
        skin = "skin", wrap = "wrap", rclick_hint = "r-click weapon: remove skin",
        unlock_all = "unlock all", inverted = "inverted", favorited = "favorited",
    },
    korean = {
        studs = "%.0f 스터드", studs_short = "%d 스터드", select_weapon = "무기를 먼저 선택하세요",
        apply = "적용", apply_all = "전체 적용", language = "언어",
        cosmetic_title = "코스메틱 변경", weapons = "무기", cosmetics = "코스메틱",
        filter_weapons = "무기 검색...", filter_cosmetics = "코스메틱 검색...",
        skin = "스킨", wrap = "랩", rclick_hint = "우클릭: 스킨 제거",
        unlock_all = "전체 해제", inverted = "반전", favorited = "즐겨찾기",
    },
    spanish = {
        studs = "%.0f studs", studs_short = "%d studs", select_weapon = "selecciona un arma primero",
        apply = "aplicar", apply_all = "aplicar a todos", language = "idioma",
        cosmetic_title = "cambiador de cosmÃ©ticos", weapons = "armas", cosmetics = "cosmÃ©ticos",
        filter_weapons = "filtrar armas...", filter_cosmetics = "filtrar cosmÃ©ticos...",
        skin = "skin", wrap = "wrap", rclick_hint = "clic derecho: quitar skin",
        unlock_all = "desbloquear todo", inverted = "invertido", favorited = "favorito",
    },
}
getgenv().InstanceTranslateWeapon = function(name)
    if not name or type(name) ~= "string" then return name end
    local lang = getgenv().InstanceLanguage or "chinese"
    local pack = InstanceWeaponTranslations[lang] or InstanceWeaponTranslations.chinese
    return (pack and pack[name]) or name
end
getgenv().InstanceTranslateLabel = function(text)
    if not text or type(text) ~= "string" then return text end
    local lang = getgenv().InstanceLanguage or "chinese"
    local translated = getgenv().InstanceTranslateWeapon(text)
    if translated ~= text then return translated end
    return text
end
getgenv().InstanceGetUiFont = function()
    if Library and Library.Font then
        return Library.Font
    end
    return getgenv().InstanceUIFont or Enum.Font.Roboto
end
getgenv().InstanceL = function(key, ...)
    local lang = getgenv().InstanceLanguage or "chinese"
    local pack = InstanceLocaleTable[lang] or InstanceLocaleTable.chinese
    local template = pack[key] or InstanceLocaleTable.chinese[key] or key
    if select("#", ...) > 0 then
        return string.format(template, ...)
    end
    return template
end
local InstanceFontHttp = game:GetService("HttpService")
local InstanceFontSources = {
    chinese = { file = "instance_ui_zh.otf", fontFile = "instance_ui_zh.font", name = "InstanceUI_Zh", url = "https://github.com/googlefonts/noto-cjk/raw/main/Sans/OTF/TraditionalChinese/NotoSansCJKtc-Regular.otf" },
    english = { file = "instance_ui_en.otf", fontFile = "instance_ui_en.font", name = "InstanceUI_En", url = "https://github.com/nyrus573l/esp-fonts/raw/refs/heads/main/fortnite.otf" },
    korean = { file = "instance_ui_ko.otf", fontFile = "instance_ui_ko.font", name = "InstanceUI_Ko", url = "https://github.com/googlefonts/noto-cjk/raw/main/Sans/OTF/Korean/NotoSansCJKkr-Regular.otf" },
    spanish = { file = "instance_ui_es.otf", fontFile = "instance_ui_es.font", name = "InstanceUI_Es", url = "https://github.com/nyrus573l/esp-fonts/raw/refs/heads/main/fortnite.otf" },
}
local function loadInstanceLanguageFont(lang)
    lang = lang or getgenv().InstanceLanguage or "chinese"
    local src = InstanceFontSources[lang] or InstanceFontSources.chinese
    local ok, face = pcall(function()
        if isfile and writefile and getcustomasset then
            if not isfile(src.file) then
                writefile(src.file, game:HttpGet(src.url))
            end
            if isfile(src.fontFile) then pcall(function() delfile(src.fontFile) end) end
            local fontdata = { name = src.name, faces = {{ name = "Regular", weight = 400, style = "normal", assetId = getcustomasset(src.file) }} }
            writefile(src.fontFile, InstanceFontHttp:JSONEncode(fontdata))
            return Font.new(getcustomasset(src.fontFile))
        end
        return nil
    end)
    if ok and face then
        getgenv().InstanceUIFont = face
        return face
    end
    getgenv().InstanceUIFont = Font.new("rbxasset://fonts/families/GothamSSm.json", Enum.FontWeight.Medium)
    return getgenv().InstanceUIFont
end
getgenv().InstanceReloadLanguageFont = function(lang)
    lang = lang or getgenv().InstanceLanguage or "chinese"
    return loadInstanceLanguageFont(lang)
end
task.defer(function()
    pcall(function()
        getgenv().InstanceReloadLanguageFont(getgenv().InstanceLanguage)
    end)
end)
getgenv().InstanceDrawingTextPool = getgenv().InstanceDrawingTextPool or {}
getgenv().InstanceTrackDrawingText = function(obj)
    table.insert(getgenv().InstanceDrawingTextPool, obj)
    pcall(function()
        local face = getgenv().InstanceUIFont
        if face and obj.FontFace ~= nil then obj.FontFace = face end
    end)
    return obj
end
getgenv().InstanceApplyDrawingUIFont = function()
    local face = getgenv().InstanceUIFont
    if not face then return end
    for _, obj in ipairs(getgenv().InstanceDrawingTextPool) do
        pcall(function()
            if obj.FontFace ~= nil then obj.FontFace = face end
        end)
    end
end
getgenv().InstanceApplyUiFont = function(obj, textSize)
    if not obj then return end
    if textSize then obj.TextSize = textSize end
    local font = getgenv().InstanceGetUiFont()
    pcall(function()
        if typeof(font) == "Font" then
            obj.FontFace = font
        else
            obj.Font = font
        end
    end)
end
getgenv().InstanceApplyUIFont = function()
    local face = getgenv().InstanceGetUiFont()
    if not face then return end
    getgenv().InstanceUIFont = face
    if _G.ESPObjects then
        for _, box in pairs(_G.ESPObjects) do
            if box and box.text then
                for _, lbl in pairs(box.text) do
                    if typeof(lbl) == "Instance" and lbl:IsA("TextLabel") then
                        lbl.FontFace = face
                    end
                end
            end
        end
    end
    if getgenv().InstanceApplyDrawingUIFont then pcall(getgenv().InstanceApplyDrawingUIFont) end
    if getgenv().InstanceApplyKbListTheme then pcall(getgenv().InstanceApplyKbListTheme) end
end
getgenv().InstanceHudFonts = {
    { n = "gotham", draw = 2, face = function() return Font.new("rbxasset://fonts/families/GothamSSm.json", Enum.FontWeight.Medium) end },
    { n = "code", draw = 3, face = function() return Font.fromEnum(Enum.Font.Code) end },
    { n = "roboto", draw = 1, face = function() return Font.fromEnum(Enum.Font.Roboto) end },
    { n = "builder", draw = 0, face = function() return Font.fromEnum(Enum.Font.BuilderSans) end },
    { n = "arial", draw = 1, face = function() return Font.fromEnum(Enum.Font.Arial) end },
    { n = "legacy", draw = 0, face = function() return Font.fromEnum(Enum.Font.Legacy) end },
    { n = "source", draw = 2, face = function() return Font.fromEnum(Enum.Font.SourceSans) end },
    { n = "custom", draw = 2, face = function() return getgenv().InstanceUIFont or Font.fromEnum(Enum.Font.Gotham) end },
}
getgenv().InstanceHudFontNames = {}
for i, slot in ipairs(getgenv().InstanceHudFonts) do
    getgenv().InstanceHudFontNames[i] = slot.n
end
getgenv().InstanceHudFontIdx = 1
getgenv().InstanceHudDrawFont = 2
getgenv().InstanceHudFontIndexByName = function(name)
    for i, slot in ipairs(getgenv().InstanceHudFonts) do
        if slot.n == name then return i end
    end
    return 1
end
getgenv().InstanceApplyHudFont = function(idx)
    idx = math.clamp(tonumber(idx) or getgenv().InstanceHudFontIdx or 1, 1, #getgenv().InstanceHudFonts)
    local slot = getgenv().InstanceHudFonts[idx]
    getgenv().InstanceHudFontIdx = idx
    getgenv().InstanceHudDrawFont = slot.draw or 2
    local face
    pcall(function() face = slot.face() end)
    if face then getgenv().InstanceEspUiFont = face end
    if _G.ESPObjects then
        for _, box in pairs(_G.ESPObjects) do
            if box and box.text then
                for _, lbl in pairs(box.text) do
                    if typeof(lbl) == "Instance" and lbl:IsA("TextLabel") and face then
                        lbl.FontFace = face
                    end
                end
            end
        end
    end
    for _, obj in ipairs(getgenv().InstanceDrawingTextPool or {}) do
        pcall(function()
            if obj.Font ~= nil then obj.Font = getgenv().InstanceHudDrawFont end
            if face and obj.FontFace ~= nil then obj.FontFace = face end
        end)
    end
end
local function alignInstanceMenuTabs()
    if not Window or not Window.Holder then return end
    local inner = Window.Holder:FindFirstChildOfClass("Frame")
    if not inner then return end
    local tabArea, tabLayout, titleLabel
    for _, child in ipairs(inner:GetChildren()) do
        if child:IsA("TextLabel") and child.TextXAlignment == Enum.TextXAlignment.Left then
            titleLabel = child
        elseif child:IsA("Frame") then
            local layout = child:FindFirstChildOfClass("UIListLayout")
            if layout and layout.FillDirection == Enum.FillDirection.Horizontal then
                tabArea = child
                tabLayout = layout
            end
        end
    end
    if not tabArea then return end
    local titleX = titleLabel and titleLabel.Position.X.Offset or 12
    local titleWidth = 0
    if titleLabel then
        pcall(function()
            titleWidth = titleLabel.TextBounds.X
        end)
        if titleWidth <= 0 then
            titleWidth = 52
        end
    end
    tabArea.Position = UDim2.new(0, titleX + titleWidth + 10, 0, 4)
    tabArea.Size = UDim2.new(1, -(titleX + titleWidth + 18), 0, 22)
    tabArea.AnchorPoint = Vector2.new(0, 0)
    if tabLayout then
        tabLayout.HorizontalAlignment = Enum.HorizontalAlignment.Left
        tabLayout.Padding = UDim.new(0, Window.TabPadding or 6)
    end
end
task.defer(alignInstanceMenuTabs)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players           = game:GetService("Players")
local Workspace         = game:GetService("Workspace")
local Camera            = workspace.CurrentCamera
local UserInputService  = game:GetService("UserInputService")
local Utility           = instanceSafeRequire(ReplicatedStorage.Modules.Utility)
local EnumLibrary       = instanceSafeRequire(ReplicatedStorage.Modules.EnumLibrary)
local LocalPlayer       = Players.LocalPlayer
_G.AspectRatioSettings = _G.AspectRatioSettings or {
    Enabled = false,
    X = 13,
    Y = 10,
}
local function getAspectStretch()
    local s = _G.AspectRatioSettings
    if s and s.Enabled then
        return s.X / s.Y
    end
    return 1
end
local function applyAspectToViewport(screenVec, cam)
    local stretch = getAspectStretch()
    if stretch == 1 then
        return screenVec
    end
    cam = cam or workspace.CurrentCamera
    if not cam then
        return screenVec
    end
    local centerY = cam.ViewportSize.Y * 0.5
    return Vector3.new(screenVec.X, centerY + (screenVec.Y - centerY) * stretch, screenVec.Z)
end
local function worldToScreen(worldPos, cam)
    cam = cam or workspace.CurrentCamera
    if not cam or not worldPos then
        return nil, false
    end
    local ok, v, onScreen = pcall(function()
        return cam:WorldToViewportPoint(worldPos)
    end)
    if not ok or not onScreen or v.Z <= 0 then
        return v, false
    end
    return applyAspectToViewport(v, cam), true
end
local function screenAnchor(xNorm, yNorm, cam)
    cam = cam or workspace.CurrentCamera
    if not cam then
        return Vector2.zero
    end
    local vs = cam.ViewportSize
    local stretch = getAspectStretch()
    local centerY = vs.Y * 0.5
    local y = centerY + (vs.Y * yNorm - centerY) * stretch
    return Vector2.new(vs.X * xNorm, y)
end
local function screenCenter(cam)
    return screenAnchor(0.5, 0.5, cam)
end
local function getUnstretchedCameraCFrame(cam)
    cam = cam or workspace.CurrentCamera
    if not cam then
        return nil
    end
    local cf = cam.CFrame
    if getAspectStretch() == 1 then
        return cf
    end
    local pos = cf.Position
    local look = cf.LookVector
    local right = cf.RightVector
    local up = right:Cross(look).Unit
    return CFrame.fromMatrix(pos, right, up, -look)
end
getgenv().InstanceGetAspectStretch = getAspectStretch
getgenv().InstanceWorldToScreen = worldToScreen
getgenv().InstanceScreenAnchor = screenAnchor
getgenv().InstanceScreenCenter = screenCenter
getgenv().InstanceGetUnstretchedCameraCFrame = getUnstretchedCameraCFrame
_G.Features = _G.Features or {}
_G.Features.CrossbowSoundId = "rbxassetid://165946246"
getgenv().InstanceCombatLastShotAt = getgenv().InstanceCombatLastShotAt or 0
local function markCombatShot()
    getgenv().InstanceCombatLastShotAt = tick()
end
getgenv().InstanceMarkCombatShot = markCombatShot
getgenv().InstanceWorldToScreenEsp = function(worldPos, cam)
    return worldToScreen(worldPos, cam)
end
local HitGroup
local damageBillboardInfoCache = setmetatable({}, { __mode = "k" })
local getDamageBillboardInfo
local startProjectileBypass
local stopProjectileBypass
do
local RightGroup = Tabs.Combat:AddLeftTabbox()
local silenttab           = RightGroup:AddTab('靜默自瞄')
local silentcustomization = RightGroup:AddTab('靜默自訂')
local AimbotGroup     = Tabs.Combat:AddRightTabbox()
local aimbotTab       = AimbotGroup:AddTab('鎖頭自瞄')
local aimbotCustomTab = AimbotGroup:AddTab('自瞄自訂')
local textureAssets, soundsassets, HPlist, restricteditems
do
    restricteditems = {
        "Flamethrower","Fists","Battle Axe","Chainsaw","Katana","Knife",
        "Riot Shield","Scythe","Maul","Trowel","Grenade","Flashbang",
        "Jump Pad","Molotov","Satchel","Smoke Grenade","War Horn",
        "Medkit","Subspace Tripmine","Warpstone"
    }
    textureAssets = {
        ["Line"]      = "",
        ["Beam"]      = "rbxassetid://12781852245",
        ["Lightning"] = "rbxassetid://446111271",
        ["Heartrate"] = "rbxassetid://5830549480",
        ["Chain"]     = "rbxassetid://9632168658",
        ["Glitch"]    = "rbxassetid://8089467613",
        ["Swirl"]     = "rbxassetid://5638168605",
        ["Neon"]      = "rbxassetid://6361963422",
        ["Plasma"]    = "rbxassetid://8993645509",
        ["Laser"]     = "rbxassetid://14549123968",
    }
    soundsassets = {
        ["Rust HS"]           = "rbxassetid://5043539486",
        ["Neverlose"]         = "rbxassetid://97643101798871",
        ["Minecraft Bow"]     = "rbxassetid://3442683707",
        ["Minecraft Hit"]     = "rbxassetid://8766809464",
        ["CSGO"]              = "rbxassetid://5764885315",
        ["Bubble"]            = "rbxassetid://6534947588",
        ["Lazer"]             = "rbxassetid://130791043",
        ["Pick"]              = "rbxassetid://1347140027",
        ["Pop"]               = "rbxassetid://198598793",
        ["Rust"]              = "rbxassetid://1255040462",
        ["Sans"]              = "rbxassetid://3188795283",
        ["Fart"]              = "rbxassetid://130833677",
        ["Big"]               = "rbxassetid://5332005053",
        ["Vine"]              = "rbxassetid://5332680810",
        ["UwU"]               = "rbxassetid://8679659744",
        ["Bruh"]              = "rbxassetid://4578740568",
        ["Skeet"]             = "rbxassetid://5633695679",
        ["Fatality"]          = "rbxassetid://6534947869",
        ["Bonk"]              = "rbxassetid://5766898159",
        ["Minecraft"]         = "rbxassetid://5869422451",
        ["Gamesense"]         = "rbxassetid://4817809188",
        ["RIFK7"]             = "rbxassetid://9102080552",
        ["Bamboo"]            = "rbxassetid://3769434519",
        ["Crowbar"]           = "rbxassetid://546410481",
        ["Weeb"]              = "rbxassetid://6442965016",
        ["Beep"]              = "rbxassetid://8177256015",
        ["Bambi"]             = "rbxassetid://8437203821",
        ["Stone"]             = "rbxassetid://3581383408",
        ["Old Fatality"]      = "rbxassetid://6607142036",
        ["Click"]             = "rbxassetid://8053704437",
        ["Ding"]              = "rbxassetid://7149516994",
        ["Snow"]              = "rbxassetid://6455527632",
        ["Laser"]             = "rbxassetid://7837461331",
        ["Mario"]             = "rbxassetid://2815207981",
        ["Steve"]             = "rbxassetid://4965083997",
        ["Call of Duty"]      = "rbxassetid://5952120301",
        ["Bat"]               = "rbxassetid://3333907347",
        ["TF2 Critical"]      = "rbxassetid://296102734",
        ["Saber"]             = "rbxassetid://8415678813",
        ["Baimware"]          = "rbxassetid://3124331820",
        ["Osu"]               = "rbxassetid://7149255551",
        ["TF2"]               = "rbxassetid://2868331684",
        ["Slime"]             = "rbxassetid://6916371803",
        ["Among Us"]          = "rbxassetid://5700183626",
        ["One"]               = "rbxassetid://7380502345",
        ["Soft Bell"]         = "rbxassetid://9114487369",
        ["Minecraft Bow Hit"] = "rbxassetid://1053296915",
    }
    HPlist = {
        "頭部","主軀幹","軀幹","上軀幹","下軀幹",
        "手臂(左)","手掌(左)","下臂(左)","上臂(左)",
        "手臂(右)","手掌(右)","下臂(右)","上臂(右)",
        "腿部(左)","腳掌(左)","小腿(左)","大腿(左)",
        "腿部(右)","腳掌(右)","小腿(右)","大腿(右)",
        "頸部","後背","前胸","最近部位","隨機部位"
    }
end
local antikatana = false
local katanausers = {}
local function detectkatana()
    local lp = Players.LocalPlayer
    if not lp:FindFirstChild("PlayerScripts") then
        lp.PlayerScriptsAdded:Wait()
    end
    task.spawn(function()
        local katana, attempts = nil, 0
        while attempts < 10 do
            pcall(function()
                local m = lp.PlayerScripts.Modules.Items:FindFirstChild("Katana", true)
                if m then katana = require(m) end
            end)
            if not katana then
                for _, m in pairs(lp.PlayerScripts:GetDescendants()) do
                    if m.Name == "Katana" and m:IsA("ModuleScript") then
                        local ok, res = pcall(require, m)
                        if ok then katana = res; break end
                    end
                end
            end
            if katana and type(katana) == "table" and katana.StartAiming then break end
            attempts += 1
            task.wait(1)
        end
        if katana and type(katana) == "table" and katana.StartAiming then
            local old = katana.StartAiming
            katana.StartAiming = function(self, force)
                local fighter = self.ClientFighter
                local player  = fighter and fighter.Player
                if player then
                    katanausers[player] = true
                    local dur = self.Info.DeflectDuration or 0.6
                    task.delay(dur, function() katanausers[player] = nil end)
                end
                return old(self, force)
            end
        end
    end)
end
detectkatana()
local function katanadeflect(player)
    return katanausers[player] == true
end
local function weaponstricted(weaponName)
    if not weaponName then return false end
    for _, w in ipairs(restricteditems) do
        if weaponName == w then return true end
    end
    return false
end
local function curweap2()
    local vm = Workspace:FindFirstChild("ViewModels")
    if not vm then return nil end
    local fp = vm:FindFirstChild("FirstPerson")
    if not fp then return nil end
    for _, child in ipairs(fp:GetChildren()) do
        local parts = {}
        for p in child.Name:gmatch("[^-]+") do
            table.insert(parts, p:match("^%s*(.-)%s*$"))
        end
        if #parts >= 2 then return parts[2] end
    end
    return nil
end
local fovScreenGui = Instance.new("ScreenGui")
fovScreenGui.Name            = "FOVScreenGui"
fovScreenGui.DisplayOrder    = INSTANCE_GAMEPLAY_OVERLAY_ORDER
fovScreenGui.ResetOnSpawn    = false
fovScreenGui.IgnoreGuiInset  = true
fovScreenGui.ZIndexBehavior  = Enum.ZIndexBehavior.Sibling
fovScreenGui.Parent          = game.CoreGui
local function buildfov(name, cfg)
    local container = Instance.new("Frame")
    container.Name                   = name
    container.BackgroundTransparency = 1
    container.BorderSizePixel        = 0
    container.Visible                = false
    container.Parent                 = fovScreenGui
    local fill = Instance.new("Frame")
    fill.Size                   = UDim2.new(1, 0, 1, 0)
    fill.BackgroundColor3       = Color3.new(1, 1, 1)
    fill.BackgroundTransparency = cfg.FilledTransparency
    fill.BorderSizePixel        = 0
    fill.Visible                = false
    fill.ZIndex                 = 1
    fill.Parent                 = container
    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(1, 0)
    fillCorner.Parent       = fill
    local fillgrad = Instance.new("UIGradient")
    fillgrad.Color    = ColorSequence.new({
        ColorSequenceKeypoint.new(0, cfg.FilledColor1),
        ColorSequenceKeypoint.new(1, cfg.FilledColor2),
    })
    fillgrad.Rotation = cfg.FilledRotation
    fillgrad.Parent   = fill
    local outline = Instance.new("Frame")
    outline.Size                   = UDim2.new(1, 0, 1, 0)
    outline.BackgroundTransparency = 1
    outline.BorderSizePixel        = 0
    outline.ZIndex                 = 2
    outline.Parent                 = container
    local outlineCorner = Instance.new("UICorner")
    outlineCorner.CornerRadius = UDim.new(1, 0)
    outlineCorner.Parent       = outline
    local stroke = Instance.new("UIStroke")
    stroke.Color           = Color3.new(1, 1, 1)
    stroke.Thickness       = cfg.OutlineThickness
    stroke.Transparency    = cfg.OutlineTransparency
    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    stroke.Parent          = outline
    local strokegrad = Instance.new("UIGradient")
    strokegrad.Color    = ColorSequence.new({
        ColorSequenceKeypoint.new(0, cfg.OutlineColor1),
        ColorSequenceKeypoint.new(1, cfg.OutlineColor2),
    })
    strokegrad.Rotation = cfg.OutlineRotation
    strokegrad.Parent   = stroke
    return {
        container      = container,
        fill           = fill,
        fillgrad   = fillgrad,
        stroke         = stroke,
        strokegrad = strokegrad,
    }
end
local silentFOVCfg = {
    OutlineColor1       = Color3.fromRGB(255, 255, 255),
    OutlineColor2       = Color3.fromRGB(255, 255, 255),
    OutlineRotation     = 0,
    OutlineThickness    = 1.5,
    OutlineTransparency = 0,
    FilledEnabled       = false,
    FilledColor1        = Color3.fromRGB(255, 255, 255),
    FilledColor2        = Color3.fromRGB(0, 0, 0),
    FilledRotation      = 0,
    FilledTransparency  = 0.7,
    FilledAnimated      = false,
    FilledSpeed         = 1,
    SpinOn              = false,
    SpinSpd             = 1,
}
local sFOV                = buildfov("SilentFOV", silentFOVCfg)
local silentFOVContainer  = sFOV.container
local silentFOVFill       = sFOV.fill
local silentFOVFillGrad   = sFOV.fillgrad
local silentFOVStroke     = sFOV.stroke
local silentFOVStrokeGrad = sFOV.strokegrad
local function silentlinegrad()
    silentFOVStrokeGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, silentFOVCfg.OutlineColor1),
        ColorSequenceKeypoint.new(1, silentFOVCfg.OutlineColor2),
    })
end
local function updsilentgrad()
    silentFOVFillGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, silentFOVCfg.FilledColor1),
        ColorSequenceKeypoint.new(1, silentFOVCfg.FilledColor2),
    })
end
local aimbotFOVCfg = {
    OutlineColor1       = Color3.fromRGB(255, 255, 255),
    OutlineColor2       = Color3.fromRGB(255, 255, 255),
    OutlineRotation     = 0,
    OutlineThickness    = 1.5,
    OutlineTransparency = 0,
    FilledEnabled       = false,
    FilledColor1        = Color3.fromRGB(255, 255, 255),
    FilledColor2        = Color3.fromRGB(0, 0, 0),
    FilledRotation      = 0,
    FilledTransparency  = 0.7,
    FilledAnimated      = false,
    FilledSpeed         = 1,
    SpinOn              = false,
    SpinSpd             = 1,
}
local aFOV                = buildfov("AimbotFOV", aimbotFOVCfg)
local aimbotFOVContainer  = aFOV.container
local aimbotFOVFill       = aFOV.fill
local aimbotFOVFillGrad   = aFOV.fillgrad
local aimbotFOVStroke     = aFOV.stroke
local aimbotFOVStrokeGrad = aFOV.strokegrad
local function updaimbotoutlinegrad()
    aimbotFOVStrokeGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, aimbotFOVCfg.OutlineColor1),
        ColorSequenceKeypoint.new(1, aimbotFOVCfg.OutlineColor2),
    })
end
local function updaimbotfillgrad()
    aimbotFOVFillGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, aimbotFOVCfg.FilledColor1),
        ColorSequenceKeypoint.new(1, aimbotFOVCfg.FilledColor2),
    })
end
local bulletTracer = { enabled=false, color=Color3.fromRGB(255,255,255), style="Line", glow=0, size=1, duration=3, fadeTime=0.5 }
local DISABLE_TRACERS = false
local hitSound     = { enabled=false, style="Rust HS", volume=0.5, pitch=1.0 }
local localHitTargets = setmetatable({}, { __mode = "k" })
local silentAim    = { enabled=false, hitPart="Head", fovRadius=60, autoShoot=false, followMuzzle=false, hitChance=100 }
local aimbot       = {
    enabled = false,
    masterEnabled = false,
    keyMode = "toggle",
    showFov = false,
    targetPart = "Head",
    fovRadius = 60,
    smoothness = 2,
    aimCurve = "Linear",
    followMuzzle = false,
    lockedTarget = nil,
    smoothCF = nil,
    visibleOnly = false,
}
local backshoot    = { enabled=false, connection=nil, target=nil, origCFrame=nil }
local bulletTracers    = {}
local lastShotTime     = 0
local lastShootSoundAt = 0
local shootCooldown    = 0.1
local curtarget    = nil
local targetlasthp = setmetatable({}, { __mode = "k" })
local lastHitTime      = 0
Players.PlayerRemoving:Connect(function(player)
    targetlasthp[player] = nil
end)
local function muzzlepos()
    local vm = Workspace:FindFirstChild("ViewModels")
    if not vm then return nil end
    local fp = vm:FindFirstChild("FirstPerson")
    if not fp then return nil end
    local pn = LocalPlayer.Name
    for _, model in pairs(fp:GetChildren()) do
        if model:IsA("Model") and model.Name:find("^"..pn) then
            local iv = model:FindFirstChild("ItemVisual")
            if iv then
                local b = iv:FindFirstChild("Body")
                if b then
                    local bp = b:FindFirstChild("BodyPrimary")
                    if bp then
                        local muzzle = bp:FindFirstChild("_muzzle")
                        if muzzle and muzzle:IsA("Attachment") then
                            return muzzle.WorldPosition
                        end
                    end
                end
            end
        end
    end
    return nil
end
local function screenpos2(worldPos)
    if not worldPos then return nil end
    local sp, ok = worldToScreen(worldPos, Camera)
    if not ok then return nil end
    return Vector2.new(sp.X, sp.Y)
end
local function silentfovcenter()
    if silentAim.followMuzzle then
        local s = screenpos2(muzzlepos())
        if s then return s end
    end
    return screenCenter(Camera)
end
local function aimbotfovcenter()
    if aimbot.followMuzzle then
        local s = screenpos2(muzzlepos())
        if s then return s end
    end
    return screenCenter(Camera)
end
local function makebullettracer(pos3, endPos, isHit)
    if DISABLE_TRACERS then return nil end
    if isHit then
        local mp = muzzlepos()
        if mp then pos3 = mp end
    end
    local cfg = bulletTracer
    if isHit and cfg.style == "Line" then
        local dir    = endPos - pos3
        local dist   = dir.Magnitude
        local segs   = {}
        local segLen = 5
        for i = 1, math.ceil(dist/segLen) do
            local s  = pos3 + dir.Unit*((i-1)*segLen)
            local e  = pos3 + dir.Unit*math.min(i*segLen, dist)
            local ln = Drawing.new("Line")
            ln.Thickness    = 2*cfg.size
            ln.Color        = cfg.color
            ln.Transparency = 1
            ln.Visible      = false
            table.insert(segs, {Line=ln, StartPos=s, EndPos=e})
        end
        local t = {
            Segments      = segs,
            Lifetime      = cfg.duration,
            CreatedTime   = tick(),
            IsHitTracer   = true,
            Is2D          = true,
            FadeStartTime = tick()+cfg.duration-cfg.fadeTime,
            StartPos      = pos3,
            EndPos        = endPos,
        }
        table.insert(bulletTracers, t)
        return t
    end
    local a0   = Instance.new("Attachment"); a0.Parent = workspace.Terrain
    local a1   = Instance.new("Attachment"); a1.Parent = workspace.Terrain
    local beam = Instance.new("Beam")
    beam.Attachment0 = a0
    beam.Attachment1 = a1
    beam.Color       = ColorSequence.new(cfg.color)
    local bw = cfg.style=="Laser" and 0.02 or (cfg.style=="Line" and 0.05 or 0.15)
    beam.Width0        = bw*cfg.size
    beam.Width1        = bw*cfg.size
    beam.Transparency  = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(0.8, 0.1),
        NumberSequenceKeypoint.new(1, 0.5),
    })
    beam.FaceCamera    = false
    beam.LightEmission = cfg.glow
    beam.LightInfluence = 1-cfg.glow
    local glow = nil
    if cfg.glow > 0.3 then
        glow            = Instance.new("PointLight")
        glow.Brightness = cfg.glow*2
        glow.Range      = 10*cfg.size
        glow.Color      = cfg.color
        glow.Parent     = a1
    end
    if cfg.style == "Line" then
        beam.Texture       = ""
        beam.TextureLength = 1
        beam.TextureSpeed  = 0
    elseif textureAssets[cfg.style] then
        beam.Texture       = textureAssets[cfg.style]
        beam.TextureLength = 4
        beam.TextureSpeed  = 1
    else
        beam.Texture = ""
    end
    beam.Parent        = workspace.Terrain
    a0.WorldPosition   = pos3
    a1.WorldPosition   = endPos
    local t = {
        Line          = beam,
        Attachment0   = a0,
        Attachment1   = a1,
        Light         = glow,
        Lifetime      = cfg.duration,
        CreatedTime   = tick(),
        IsHitTracer   = isHit,
        Is2D          = false,
        FadeStartTime = tick()+cfg.duration-cfg.fadeTime,
    }
    table.insert(bulletTracers, t)
    return t
end
local function updateTracerGlow()
    for _, tr in ipairs(bulletTracers) do
        if tr and not tr.Is2D and tr.Line then
            local age = tick()-tr.CreatedTime
            local cfg = bulletTracer
            if age >= tr.FadeStartTime then
                local fp = math.clamp((age-tr.FadeStartTime)/cfg.fadeTime, 0, 1)
                tr.Line.Transparency = NumberSequence.new({
                    NumberSequenceKeypoint.new(0, fp),
                    NumberSequenceKeypoint.new(0.8, fp+0.1),
                    NumberSequenceKeypoint.new(1, 1),
                })
                if tr.Line.LightEmission > 0 then
                    tr.Line.LightEmission = cfg.glow*(1-fp)
                end
                if tr.Light then
                    tr.Light.Brightness = tr.Light.Brightness*(1-fp)
                end
            end
        end
    end
end
local function findShotMuzzlePosition()
    local myChar = LocalPlayer.Character
    if not myChar then
        local cam = workspace.CurrentCamera
        return cam and (cam.CFrame.Position + cam.CFrame.LookVector * 4) or Vector3.zero
    end
    local vm = Workspace:FindFirstChild("ViewModels")
    if vm then
        local fp = vm:FindFirstChild("FirstPerson")
        if fp then
            for _, model in ipairs(fp:GetChildren()) do
                if not model:IsA("Model") then
                    continue
                end
                local muzzle = model:FindFirstChild("Muzzle")
                    or model:FindFirstChild("MuzzleFlash")
                    or model:FindFirstChild("Barrel")
                    or model:FindFirstChild("GunTip")
                    or model:FindFirstChild("Flash")
                    or model:FindFirstChild("Fire")
                    or model:FindFirstChild("Tip")
                if muzzle then
                    if muzzle:IsA("Attachment") then
                        return muzzle.WorldPosition
                    end
                    if muzzle:IsA("BasePart") then
                        return muzzle.Position
                    end
                end
                for _, part in ipairs(model:GetChildren()) do
                    if part:IsA("BasePart") then
                        local pn = part.Name:lower()
                        if pn:find("tip") or pn:find("barrel") or pn:find("muzzle") or pn:find("flash") or pn:find("fire") or pn:find("gun") then
                            return part.Position
                        end
                    end
                end
                local pp = model.PrimaryPart or model:FindFirstChildWhichIsA("BasePart")
                if pp then
                    return pp.Position
                end
            end
        end
    end
    local cam = workspace.CurrentCamera
    if cam then
        return cam.CFrame.Position + cam.CFrame.LookVector * 4
    end
    local root = myChar:FindFirstChild("HumanoidRootPart")
    return root and root.Position or Vector3.zero
end
local trackedAmmo = nil
local bulletDetectConn = nil
local projectileDetectConn = nil
local vmSoundConn = nil
_G.Features = _G.Features or {}
_G.Features.DisableGunSounds = _G.Features.DisableGunSounds or false
local function shootSoundsActive()
    return _G.Features.DisableGunSounds == true
end
local function restoreGunSoundVolumes()
    local function tryRestore(root)
        if not root then return end
        for _, d in ipairs(root:GetDescendants()) do
            if d:IsA("Sound") and isRivalsGunSound(d) and not d:GetAttribute("InstanceShootSound") then
                pcall(function()
                    if d.Volume <= 0 then
                        d.Volume = 1
                    end
                end)
            elseif d:IsA("SoundGroup") then
                pcall(function()
                    if d.Volume <= 0 then
                        d.Volume = 1
                    end
                end)
            end
        end
    end
    tryRestore(workspace:FindFirstChild("ViewModels"))
    local cam = workspace.CurrentCamera
    if cam then
        tryRestore(cam)
    end
    local char = LocalPlayer.Character
    if char then
        tryRestore(char)
    end
end
local function bulletFeedbackActive()
    return bulletTracer.enabled
end
local function getFighterController()
    local ps = LocalPlayer:FindFirstChild("PlayerScripts")
    if not ps then
        return nil
    end
    local controllers = ps:FindFirstChild("Controllers")
    if not controllers then
        return nil
    end
    local fighterModule = controllers:FindFirstChild("FighterController")
    if not fighterModule or not fighterModule:IsA("ModuleScript") then
        return nil
    end
    local ok, ctrl = pcall(require, fighterModule)
    if ok then
        return ctrl
    end
    return nil
end
local function getLocalEquippedAmmo()
    local ctrl = getFighterController()
    if ctrl and ctrl.LocalFighter and ctrl.LocalFighter.EquippedItem then
        local item = ctrl.LocalFighter.EquippedItem
        local current = item:Get("CurrentAmmo")
        if current == nil then
            current = item:Get("Ammo")
        end
        if current == nil then
            current = item:Get("Bullets")
        end
        local maxAmmo = item:Get("MaxAmmo") or item:Get("MaxBullets") or 0
        if current ~= nil then
            return current, maxAmmo
        end
    end
    local pg = LocalPlayer:FindFirstChild("PlayerGui")
    if pg then
        for _, v in ipairs(pg:GetDescendants()) do
            if v:IsA("Frame") and v.Visible then
                local reserve = v:FindFirstChild("Reserve")
                if reserve and v:FindFirstChild("Icon") and v:FindFirstChild("ItemName") then
                    local ammoLabel = reserve:FindFirstChild("Ammo")
                    if ammoLabel then
                        local current = tonumber(ammoLabel.Text:match("%d+")) or 0
                        return current, current
                    end
                end
            end
        end
    end
    return nil, nil
end
local function isProjectilePartName(name)
    if not name then
        return false
    end
    return name == "Slingshot"
        or name == "CoreProjectile"
        or name == "OuterProjectile"
        or name:find("Projectile", 1, true) ~= nil
end
local function isLikelyLocalProjectile(inst)
    if not inst then
        return false
    end
    local part = inst:IsA("BasePart") and inst or inst:FindFirstChildWhichIsA("BasePart")
    if not part then
        if inst:IsA("Model") then
            part = inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart")
        end
    end
    if not part then
        return false
    end
    if not isProjectilePartName(inst.Name) and not isProjectilePartName(part.Name) then
        local namedChild = inst:FindFirstChild("CoreProjectile", true)
            or inst:FindFirstChild("OuterProjectile", true)
            or inst:FindFirstChild("Slingshot", true)
        if not namedChild then
            return false
        end
        part = namedChild:IsA("BasePart") and namedChild or namedChild:FindFirstChildWhichIsA("BasePart") or part
    end
    local muzzle = findShotMuzzlePosition()
    if (part.Position - muzzle).Magnitude <= 45 then
        return true
    end
    local cam = workspace.CurrentCamera
    if cam and (part.Position - cam.CFrame.Position).Magnitude <= 45 then
        return true
    end
    local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
    if myRoot and (part.Position - myRoot.Position).Magnitude <= 45 then
        return true
    end
    return false
end
local function isRivalsGunSound(sound)
    if typeof(sound) ~= "Instance" or not sound:IsA("Sound") then
        return false
    end
    if sound:GetAttribute("InstanceShootSound") then
        return false
    end
    local parent = sound.Parent
    if not parent then
        return false
    end
    local vm = workspace:FindFirstChild("ViewModels")
    if vm and sound:IsDescendantOf(vm) then
        return true
    end
    local cam = workspace.CurrentCamera
    if cam and sound:IsDescendantOf(cam) then
        return true
    end
    local char = LocalPlayer.Character
    if char and sound:IsDescendantOf(char) then
        local n = sound.Name:lower()
        if n:find("gun") or n:find("fire") or n:find("shoot") or n:find("weapon")
            or n:find("muzzle") or n:find("shell") or n:find("reload")
            or n:find("bolt") or n:find("chamber") or n:find("rifle")
            or n:find("pistol") or n:find("shotgun") or n:find("bullet") then
            return true
        end
    end
    return false
end
local function silenceRivalsGunSound(sound)
    if not isRivalsGunSound(sound) then
        return
    end
    pcall(function()
        sound:Stop()
    end)
    sound.Volume = 0
end
local function bindGunSoundMuteGuard(sound)
    if typeof(sound) ~= "Instance" or not sound:IsA("Sound") or sound:GetAttribute("InstanceShootSound") then
        return
    end
    if not sound:GetAttribute("InstanceGunMuteBound") then
        sound:SetAttribute("InstanceGunMuteBound", true)
        sound:GetPropertyChangedSignal("Volume"):Connect(function()
            if shootSoundsActive() and isRivalsGunSound(sound) then
                pcall(function()
                    sound.Volume = 0
                end)
            end
        end)
        sound:GetPropertyChangedSignal("Playing"):Connect(function()
            if not sound.Playing or not isRivalsGunSound(sound) then
                return
            end
            task.defer(function()
                if bulletFeedbackActive() then
                    handleLocalShot(true)
                else
                    registerLocalShot(true)
                end
            end)
            if shootSoundsActive() then
                silenceRivalsGunSound(sound)
            end
        end)
    end
    if shootSoundsActive() then
        silenceRivalsGunSound(sound)
    end
end
local function refreshGunSoundMute()
    if not shootSoundsActive() then
        return
    end
    local vm = workspace:FindFirstChild("ViewModels")
    if vm then
        for _, d in ipairs(vm:GetDescendants()) do
            if d:IsA("Sound") or d:IsA("SoundGroup") then
                if d:IsA("Sound") then
                    bindGunSoundMuteGuard(d)
                else
                    d.Volume = 0
                end
            end
        end
    end
    local cam = workspace.CurrentCamera
    if cam then
        for _, d in ipairs(cam:GetDescendants()) do
            if d:IsA("Sound") then
                bindGunSoundMuteGuard(d)
            end
        end
    end
end
getgenv().InstanceRefreshGunSoundMute = refreshGunSoundMute
local function registerLocalShot(bypassCooldown)
    local cw = curweap2()
    if not cw or weaponstricted(cw) then
        return
    end
    local now = tick()
    if not bypassCooldown and now - lastShotTime < shootCooldown then
        return
    end
    lastShotTime = now
    markCombatShot()
end
local function handleLocalShot(bypassCooldown)
    registerLocalShot(bypassCooldown)
    local muzzlePos = findShotMuzzlePosition()
    local endPos
    local hitInstance
    if muzzlePos then
        local camCFrame = Camera.CFrame
        endPos = camCFrame.Position + camCFrame.LookVector * 1000
        local params = RaycastParams.new()
        params.FilterDescendantsInstances = { LocalPlayer.Character }
        params.FilterType = Enum.RaycastFilterType.Blacklist
        local res = workspace:Raycast(muzzlePos, (endPos - muzzlePos).Unit * 1000, params)
        if res then
            endPos = res.Position
            hitInstance = res.Instance
        end
    end
    if hitInstance then
        notifyProjectileImpact(hitInstance)
    end
    if not bulletTracer.enabled or not muzzlePos then
        return
    end
    makebullettracer(muzzlePos, endPos, hitInstance ~= nil)
end
getgenv().InstanceHandleLocalShot = handleLocalShot
local function startAmmoBulletDetection()
    if bulletDetectConn then
        return
    end
    local nextAmmoCheck = 0
    bulletDetectConn = RunService.Heartbeat:Connect(function()
        local now = tick()
        if now < nextAmmoCheck then
            return
        end
        nextAmmoCheck = now + 0.25
        pcall(function()
            if shootSoundsActive() then
                refreshGunSoundMute()
            end
            local ammoNow = getLocalEquippedAmmo()
            if ammoNow == nil then
                trackedAmmo = nil
                return
            end
            if trackedAmmo ~= nil and ammoNow < trackedAmmo then
                local fired = math.floor(trackedAmmo - ammoNow)
                for i = 1, fired do
                    if bulletFeedbackActive() then
                        handleLocalShot(true)
                    else
                        registerLocalShot(true)
                    end
                end
            end
            trackedAmmo = ammoNow
        end)
    end)
end
local function bindProjectileImpactDetection(projectile)
    if not projectile then
        return
    end
    local handled = false
    local playerFromHitPartFn = getPlayerFromHitPart
    local notifyImpactFn = notifyProjectileImpact
    local function onTouched(hit)
        if handled or not hit or not hit.Parent then
            return
        end
        if type(notifyImpactFn) == "function" then
            notifyImpactFn(hit)
        end
        if type(playerFromHitPartFn) ~= "function" then
            return
        end
        local plr, hum = playerFromHitPartFn(hit)
        if not plr or not hum or plr == player then
            handled = true
            return
        end
        handled = true
    end
    local function bindPart(part)
        if not part or not part:IsA("BasePart") then
            return
        end
        part.Touched:Connect(onTouched)
    end
    bindPart(projectile)
    for _, child in ipairs(projectile:GetDescendants()) do
        bindPart(child)
    end
end
local function startProjectileBulletDetection()
    if projectileDetectConn then
        return
    end
    projectileDetectConn = workspace.DescendantAdded:Connect(function(d)
        if not isLikelyLocalProjectile(d) then
            return
        end
        task.defer(function()
            if bulletFeedbackActive() then
                handleLocalShot(true)
            else
                registerLocalShot(true)
            end
            bindProjectileImpactDetection(d)
        end)
    end)
end
local function bindCombatShotSounds(root)
    if not root then
        return
    end
    for _, d in ipairs(root:GetDescendants()) do
        if d:IsA("Sound") then
            bindGunSoundMuteGuard(d)
        end
    end
end
local realShotHookInstalled = false
local function setupShootDetection()
    if realShotHookInstalled then
        return
    end
    realShotHookInstalled = true
    startAmmoBulletDetection()
    startProjectileBulletDetection()
    local vm = workspace:FindFirstChild("ViewModels")
    if not vm then
        vm = workspace:WaitForChild("ViewModels", 10)
    end
    if vm and not vmSoundConn then
        bindCombatShotSounds(vm)
        vmSoundConn = vm.DescendantAdded:Connect(function(d)
            if d:IsA("Sound") then
                bindGunSoundMuteGuard(d)
            elseif d:IsA("SoundGroup") and shootSoundsActive() then
                pcall(function()
                    d.Volume = 0
                end)
            end
        end)
    end
    local cam = workspace.CurrentCamera
    if cam then
        bindCombatShotSounds(cam)
    end
    UserInputService.InputBegan:Connect(function(input, gameProcessed)
        if gameProcessed then
            return
        end
        if input.UserInputType ~= Enum.UserInputType.MouseButton1 and input.UserInputType ~= Enum.UserInputType.Touch then
            return
        end
        if UserInputService:GetFocusedTextBox() then
            return
        end
        if bulletFeedbackActive() then
            handleLocalShot(false)
        else
            registerLocalShot(false)
        end
    end)
    refreshGunSoundMute()
end
task.defer(setupShootDetection)
local function playHS()
    local id = soundsassets[hitSound.style]
    if not id then return end
    local snd    = Instance.new("Sound")
    snd.SoundId  = id
    snd.Volume   = hitSound.volume
    snd.Pitch    = hitSound.pitch
    local cam    = workspace.CurrentCamera
    if cam then
        local att = Instance.new("Attachment")
        att.Parent = cam
        snd.Parent = att
    else
        snd.Parent = workspace
    end
    snd:Play()
    game:GetService("Debris"):AddItem(snd, 5)
    if snd.Parent then
        game:GetService("Debris"):AddItem(snd.Parent, 5)
    end
end
local function checkForHit()
    if not curtarget then return end
    local char = curtarget
    if not char or not char.Parent then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    local tp = Players:GetPlayerFromCharacter(char)
    if not tp then return end
    local lastHp = targetlasthp[tp] or hum.Health
    if hum.Health < lastHp then
        local myChar = LocalPlayer.Character
        if myChar and myChar:FindFirstChild("HumanoidRootPart") then
            local tr = char:FindFirstChild("HumanoidRootPart")
            if tr then
                local dist = (myChar.HumanoidRootPart.Position - tr.Position).Magnitude
                if dist <= 1500 then
                    local dir    = (tr.Position - myChar.HumanoidRootPart.Position).Unit
                    local params = RaycastParams.new()
                    params.FilterDescendantsInstances = {myChar, char}
                    params.FilterType = Enum.RaycastFilterType.Exclude
                    local res     = workspace:Raycast(myChar.HumanoidRootPart.Position, dir*dist, params)
                    local visible = true
                    if res then
                        local hp = res.Instance.Parent
                        if hp ~= char and hp.Parent ~= char then visible = false end
                    end
                    if visible and tick()-lastHitTime > 0.05 then
                        lastHitTime = tick()
                        if hitSound.enabled then task.spawn(playHS) end
                    end
                end
            end
        end
    end
    targetlasthp[tp] = hum.Health
end
RunService.RenderStepped:Connect(function()
    local showSilentFOV = silentFOVContainer.Visible
    local showAimbotFOV = aimbotFOVContainer.Visible
    local hasTracers     = #bulletTracers > 0
    if not showSilentFOV and not showAimbotFOV and not hasTracers then
        return
    end
    if showSilentFOV then
        local c = silentfovcenter()
        local r = silentAim.fovRadius
        silentFOVContainer.Size     = UDim2.fromOffset(r*2, r*2)
        silentFOVContainer.Position = UDim2.fromOffset(c.X-r, c.Y-r)
        if silentFOVCfg.FilledAnimated then
            silentFOVFillGrad.Rotation = math.sin(tick()*silentFOVCfg.FilledSpeed)*180 + silentFOVCfg.FilledRotation
        elseif silentFOVCfg.SpinOn then
            silentFOVFillGrad.Rotation = silentFOVCfg.FilledRotation + (tick() * silentFOVCfg.SpinSpd * 90) % 360
        end
        if silentFOVCfg.SpinOn then
            silentFOVStrokeGrad.Rotation = silentFOVCfg.OutlineRotation + (tick() * silentFOVCfg.SpinSpd * 90) % 360
        end
    end
    if showAimbotFOV then
        local c = aimbotfovcenter()
        local r = aimbot.fovRadius
        aimbotFOVContainer.Size     = UDim2.fromOffset(r*2, r*2)
        aimbotFOVContainer.Position = UDim2.fromOffset(c.X-r, c.Y-r)
        if aimbotFOVCfg.FilledAnimated then
            aimbotFOVFillGrad.Rotation = math.sin(tick()*aimbotFOVCfg.FilledSpeed)*180 + aimbotFOVCfg.FilledRotation
        elseif aimbotFOVCfg.SpinOn then
            aimbotFOVFillGrad.Rotation = aimbotFOVCfg.FilledRotation + (tick() * aimbotFOVCfg.SpinSpd * 90) % 360
        end
        if aimbotFOVCfg.SpinOn then
            aimbotFOVStrokeGrad.Rotation = aimbotFOVCfg.OutlineRotation + (tick() * aimbotFOVCfg.SpinSpd * 90) % 360
        end
    end
    if hasTracers then
        updateTracerGlow()
        local now   = tick()
        local cam   = Camera
        local myChar = LocalPlayer.Character
        local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
        local myPos  = myRoot and myRoot.Position
        for _, tr in ipairs(bulletTracers) do
            if tr and tr.Is2D and tr.Segments then
                local age = now - tr.CreatedTime
                for _, seg in ipairs(tr.Segments) do
                    local show = false
                    local from, to
                    local ss, ssOk = worldToScreen(seg.StartPos, cam)
                    local se, seOk = worldToScreen(seg.EndPos, cam)
                    if ssOk and seOk then
                        if not myPos or ((seg.StartPos - myPos).Magnitude >= 2 and (seg.EndPos - myPos).Magnitude >= 2) then
                            if math.abs(ss.X) <= 20000 and math.abs(ss.Y) <= 20000 and math.abs(se.X) <= 20000 and math.abs(se.Y) <= 20000 then
                                from = Vector2.new(ss.X, ss.Y)
                                to   = Vector2.new(se.X, se.Y)
                                local len = (to - from).Magnitude
                                if len > 0.1 and len < 3000 then
                                    show = true
                                end
                            end
                        end
                    end
                    if show then
                        seg.Line.From = from
                        seg.Line.To   = to
                        seg.Line.Visible = true
                        local ft = bulletTracer.fadeTime
                        if age >= tr.Lifetime - ft then
                            seg.Line.Transparency = 1 - math.clamp((age - (tr.Lifetime - ft)) / ft, 0, 1)
                        else
                            seg.Line.Transparency = 1
                        end
                    else
                        seg.Line.Visible = false
                    end
                end
            end
        end
        for i = #bulletTracers, 1, -1 do
            local tr = bulletTracers[i]
            if tr and now - tr.CreatedTime >= tr.Lifetime then
                if tr.Is2D and tr.Segments then
                    for _, seg in ipairs(tr.Segments) do
                        if seg.Line then seg.Line:Remove() end
                    end
                elseif tr.Line then
                    tr.Line:Destroy()
                end
                if tr.Attachment0 then tr.Attachment0:Destroy() end
                if tr.Attachment1 then tr.Attachment1:Destroy() end
                if tr.Light then tr.Light:Destroy() end
                table.remove(bulletTracers, i)
            end
        end
    end
    checkForHit()
end)
local function hitpartfromname(target, partName)
    local fc = function(n) return target:FindFirstChild(n) end
    if     partName == "Head" or partName == "頭部"             then return fc("Head")
    elseif partName == "HumanoidRootPart" or partName == "主軀幹" then return fc("HumanoidRootPart")
    elseif partName == "Torso" or partName == "軀幹"            then return fc("Torso") or fc("UpperTorso")
    elseif partName == "UpperTorso" or partName == "上軀幹"       then return fc("UpperTorso")
    elseif partName == "LowerTorso" or partName == "下軀幹"       then return fc("LowerTorso")
    elseif partName == "Left Arm" or partName == "手臂(左)"         then return fc("Left Arm") or fc("LeftUpperArm")
    elseif partName == "LeftHand" or partName == "手掌(左)"         then return fc("LeftHand") or fc("Left Arm")
    elseif partName == "LeftLowerArm" or partName == "下臂(左)"     then return fc("LeftLowerArm")
    elseif partName == "LeftUpperArm" or partName == "上臂(左)"     then return fc("LeftUpperArm")
    elseif partName == "Right Arm" or partName == "手臂(右)"        then return fc("Right Arm") or fc("RightUpperArm")
    elseif partName == "RightHand" or partName == "手掌(右)"        then return fc("RightHand") or fc("Right Arm")
    elseif partName == "RightLowerArm" or partName == "下臂(右)"    then return fc("RightLowerArm")
    elseif partName == "RightUpperArm" or partName == "上臂(右)"    then return fc("RightUpperArm")
    elseif partName == "Left Leg" or partName == "腿部(左)"         then return fc("Left Leg") or fc("LeftUpperLeg")
    elseif partName == "LeftFoot" or partName == "腳掌(左)"         then return fc("LeftFoot") or fc("Left Leg")
    elseif partName == "LeftLowerLeg" or partName == "小腿(左)"     then return fc("LeftLowerLeg")
    elseif partName == "LeftUpperLeg" or partName == "大腿(左)"     then return fc("LeftUpperLeg")
    elseif partName == "Right Leg" or partName == "腿部(右)"        then return fc("Right Leg") or fc("RightUpperLeg")
    elseif partName == "RightFoot" or partName == "腳掌(右)"        then return fc("RightFoot") or fc("Right Leg")
    elseif partName == "RightLowerLeg" or partName == "小腿(右)"    then return fc("RightLowerLeg")
    elseif partName == "RightUpperLeg" or partName == "大腿(右)"    then return fc("RightUpperLeg")
    elseif partName == "Neck" or partName == "頸部"             then return fc("Neck")
    elseif partName == "Back" or partName == "後背"             then return fc("Back") or fc("HumanoidRootPart")
    elseif partName == "Front" or partName == "前胸"            then return fc("Front") or fc("HumanoidRootPart")
    elseif partName == "Closest" or partName == "最近部位" then
        local camPos  = Camera.CFrame.Position
        local camLook = Camera.CFrame.LookVector
        local best, bestD = nil, math.huge
        for _, part in pairs(target:GetChildren()) do
            if part:IsA("BasePart") then
                local d = 1 - camLook:Dot((part.Position-camPos).Unit)
                if d < bestD then bestD=d; best=part end
            end
        end
        return best or fc("HumanoidRootPart")
    elseif partName == "Random" or partName == "隨機部位" then
        local list = {}
        for _, part in pairs(target:GetChildren()) do
            if part:IsA("BasePart") then table.insert(list, part) end
        end
        if #list > 0 then return list[math.random(1, #list)] end
    end
    return target:FindFirstChild("HumanoidRootPart")
end
local function shouldHitTarget()
    if silentAim.hitChance >= 100 then return true end
    if silentAim.hitChance <= 0   then return false end
    return math.random(1, 100) <= silentAim.hitChance
end
local function closestinfov(radius, center)
    local closest, closestDist = nil, math.huge
    local cam = Camera
    local playersList = Players:GetPlayers()
    for i = 1, #playersList do
        local player = playersList[i]
        if player ~= LocalPlayer then
            local char = player.Character
            if char then
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum and hum.Health > 0 and not char:FindFirstChildOfClass("ForceField") then
                    local root = char:FindFirstChild("HumanoidRootPart")
                    if root then
                        local pos, onScreen = worldToScreen(root.Position, cam)
                        if onScreen then
                            local dx = pos.X - center.X
                            local dy = pos.Y - center.Y
                            local dist = math.sqrt(dx*dx + dy*dy)
                            if dist <= radius and dist < closestDist then
                                closest = char
                                closestDist = dist
                            end
                        end
                    end
                end
            end
        end
    end
    return closest
end
local function closestplayerinfov(radius)
    local c = closestinfov(radius, silentfovcenter())
    curtarget = c
    return c
end
local localFighter   = nil
local lastFireTime   = 0
local fireCooldown   = 0.05
local function firesilent()
    if not silentAim.enabled then return end
    local cw = curweap2()
    if cw and weaponstricted(cw) then return end
    local now = tick()
    if now - lastFireTime < fireCooldown then return end
    if not shouldHitTarget() then return end
    local closest = closestplayerinfov(silentAim.fovRadius)
    if not closest then return end
    local tp = Players:GetPlayerFromCharacter(closest)
    if antikatana and tp and katanadeflect(tp) then return end
    local part = hitpartfromname(closest, silentAim.hitPart)
    if not part then return end
    local myChar = LocalPlayer.Character
    local root   = myChar and myChar:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local equipped = localFighter and localFighter.EquippedItem
    if not equipped then return end
    local objId = equipped:Get("ObjectID")
    if not objId then return end
    lastFireTime  = now
    local shootPos  = root.Position
    local targetPos = part.Position
    local data = {
        [utf8.char(1)] = {
            [utf8.char(0)] = Utility:EncodeCFrame(CFrame.new(shootPos, targetPos)),
            [utf8.char(1)] = Utility:EncodeCFrame(CFrame.new(shootPos, targetPos)),
            [utf8.char(2)] = part,
            [utf8.char(3)] = Utility:EncodeCFrame(CFrame.new(0.43, 0.25, 0.42)),
        },
    }
    pcall(function()
        ReplicatedStorage.Remotes.Replication.Fighter.UseItem:FireServer(
            objId,
            EnumLibrary:ToEnum("StartShooting"),
            data,
            nil
        )
    end)
end
RunService.Heartbeat:Connect(function()
    if silentAim.enabled then
        if silentAim.autoShoot or isShootButtonPressed() then
            firesilent()
        end
    end
end)
repeat task.wait(0.1) until game:IsLoaded()
repeat task.wait(0.1) until LocalPlayer.Parent
repeat task.wait(0.1) until LocalPlayer:FindFirstChild("PlayerScripts")
task.wait(0.8)
LocalPlayer:WaitForChild("PlayerScripts", 10)
local camController
pcall(function()
    local ctrl = LocalPlayer.PlayerScripts:WaitForChild("Controllers", 10)
    local cm   = ctrl:FindFirstChild("CameraController")
    if cm and cm:IsA("ModuleScript") then camController = require(cm) end
    local fm   = ctrl:FindFirstChild("FighterController")
    if fm and fm:IsA("ModuleScript") then
        local fc   = require(fm)
        localFighter = fc.LocalFighter
    end
end)
local function clearAimbotLock()
    aimbot.lockedTarget = nil
    aimbot.smoothCF = nil
end
local function getAimbotScreenPoint()
    if aimbot.followMuzzle then
        return aimbotfovcenter()
    end
    if IS_MOBILE then
        if MOBILE_TOUCH_STATE.touching then
            return MOBILE_TOUCH_STATE.touchCurrentPos
        end
        local cam = workspace.CurrentCamera
        if cam then
            return Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
        end
        return Vector2.zero
    end
    local loc = UserInputService:GetMouseLocation()
    return Vector2.new(loc.X, loc.Y)
end
local function isTargetVisible(targetPart, myRoot)
    if not targetPart or not targetPart.Parent then return false end
    local cacheKey = targetPart
    local cached = visibilityCache[cacheKey]
    local now = tick()
    if cached and (now - cached.t) < VISIBILITY_CACHE_TTL then
        return cached.v
    end
    local params = RaycastParams.new()
    params.FilterDescendantsInstances = {LocalPlayer.Character, targetPart.Parent}
    params.FilterType = Enum.RaycastFilterType.Blacklist
    local toTarget = targetPart.Position - myRoot.Position
    local result = workspace:Raycast(myRoot.Position, toTarget.Unit * toTarget.Magnitude, params)
    local visible = not result or (result.Instance and (result.Instance:IsDescendantOf(targetPart.Parent) or result.Instance == targetPart))
    visibilityCache[cacheKey] = {t = now, v = visible}
    return visible
end
task.spawn(function()
    while true do
        task.wait(0.5)
        local now = tick()
        for k, v in pairs(visibilityCache) do
            if not k.Parent or (now - v.t) > VISIBILITY_CACHE_TTL * 3 then
                visibilityCache[k] = nil
            end
        end
    end
end)
local function closesttocursor()
    local best, bestDist = nil, aimbot.fovRadius
    local mp = getAimbotScreenPoint()
    if not mp then
        return nil
    end
    local cam = workspace.CurrentCamera or Camera
    local myChar = LocalPlayer.Character
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
    local playersList = Players:GetPlayers()
    for i = 1, #playersList do
        local p = playersList[i]
        if p ~= LocalPlayer and p.Character then
            local part = p.Character:FindFirstChild(aimbot.targetPart)
            if part and part:IsDescendantOf(workspace) then
                local scr, on = worldToScreen(part.Position, cam)
                if on then
                    local dx = scr.X - mp.X
                    local dy = scr.Y - mp.Y
                    local dist = math.sqrt(dx * dx + dy * dy)
                    if dist < bestDist then
                        if aimbot.visibleOnly and myRoot then
                            if isTargetVisible(part, myRoot) then
                                bestDist = dist
                                best = part
                            end
                        else
                            bestDist = dist
                            best = part
                        end
                    end
                end
            end
        end
    end
    return best
end
local function getAimbotLerpAlpha(dt)
    local smoothness = math.clamp(tonumber(aimbot.smoothness) or 2, 0.1, 10)
    local curve = aimbot.aimCurve or "Linear"
    local speed = 6 / smoothness
    if curve == "Instant" then
        return 1
    elseif curve == "Expo" then
        return 1 - math.exp(-(4 / smoothness) * dt)
    elseif curve == "EaseIn" then
        local t = math.clamp(speed * dt, 0, 1)
        return t * t
    elseif curve == "EaseOut" then
        local t = math.clamp(speed * dt, 0, 1)
        return 1 - (1 - t) * (1 - t)
    elseif curve == "EaseInOut" then
        local t = math.clamp(speed * dt, 0, 1)
        if t < 0.5 then
            return 2 * t * t
        end
        return 1 - ((-2 * t + 2) ^ 2) / 2
    elseif curve == "Cubic" then
        local t = math.clamp(speed * dt, 0, 1)
        return t * t * t
    end
    return math.clamp(speed * dt, 0, 1)
end
local AIMBOT_RENDER_BIND = "InstanceAimbotUpdate"
local aimbotConnection
local aimbotUsingBind = false
local function stepAimbot(dt)
    dt = dt or (1 / 240)
    if not aimbot.enabled then
        clearAimbotLock()
        return
    end
    local cam = workspace.CurrentCamera
    if not cam then
        return
    end
    Camera = cam
    if not aimbot.lockedTarget then
        aimbot.lockedTarget = closesttocursor()
        aimbot.smoothCF = getUnstretchedCameraCFrame(cam)
        if not aimbot.lockedTarget then
            return
        end
    end
    if not aimbot.lockedTarget.Parent or not aimbot.lockedTarget:IsDescendantOf(workspace) then
        clearAimbotLock()
        return
    end
    local myChar = LocalPlayer.Character
    if not myChar then
        return
    end
    local myHead = myChar:FindFirstChild("Head")
    if not myHead then
        clearAimbotLock()
        return
    end
    if not camController then
        return
    end
    if not aimbot.smoothCF then
        aimbot.smoothCF = getUnstretchedCameraCFrame(cam)
    end
    local lookCF = CFrame.lookAt(cam.CFrame.Position, aimbot.lockedTarget.Position)
    local alpha = getAimbotLerpAlpha(dt)
    aimbot.smoothCF = aimbot.smoothCF:Lerp(lookCF, alpha)
    if camController and camController.MimicRotation then
        pcall(function()
            camController:MimicRotation(aimbot.smoothCF)
        end)
    end
end
local function updaimbot()
    if aimbotConnection then
        aimbotConnection:Disconnect()
        aimbotConnection = nil
    end
    if aimbotUsingBind then
        pcall(function()
            RunService:UnbindFromRenderStep(AIMBOT_RENDER_BIND)
        end)
        aimbotUsingBind = false
    end
    aimbotFOVContainer.Visible = aimbot.showFov
    if not aimbot.enabled then
        clearAimbotLock()
        return
    end
    local ok = pcall(function()
        RunService:UnbindFromRenderStep(AIMBOT_RENDER_BIND)
        RunService:BindToRenderStep(AIMBOT_RENDER_BIND, Enum.RenderPriority.Camera.Value + 1, stepAimbot)
    end)
    if ok then
        aimbotUsingBind = true
    else
        aimbotConnection = RunService.RenderStepped:Connect(stepAimbot)
    end
end
local function closestplayerbs()
    local best, bestD = nil, math.huge
    local sc = screenCenter(Camera)
    for _, player in Players:GetPlayers() do
        if player ~= LocalPlayer and player.Character then
            local root = player.Character:FindFirstChild("HumanoidRootPart")
            if root then
                local pos, on = worldToScreen(root.Position, Camera)
                if on then
                    local d = (sc - Vector2.new(pos.X, pos.Y)).Magnitude
                    if d < bestD then best=player.Character; bestD=d end
                end
            end
        end
    end
    return best
end
local function backshoot2()
    if backshoot.connection then backshoot.connection:Disconnect() end
    backshoot.connection = RunService.Heartbeat:Connect(function()
        local myChar = LocalPlayer.Character
        if not myChar or not myChar:FindFirstChild("HumanoidRootPart") then return end
        if not backshoot.target then return end
        local tr = backshoot.target:FindFirstChild("HumanoidRootPart")
        if not tr then return end
        local behind = tr.Position + (-tr.CFrame.LookVector*5)
        myChar.HumanoidRootPart.CFrame = CFrame.new(behind, tr.Position)
    end)
end
local function stopbs()
    if backshoot.connection then backshoot.connection:Disconnect(); backshoot.connection=nil end
end
local backshootCheckConn = nil
local function startBackshootMonitor()
    if backshootCheckConn then return end
    backshootCheckConn = RunService.Heartbeat:Connect(function()
        if not backshoot.target then
            if backshootCheckConn then
                backshootCheckConn:Disconnect()
                backshootCheckConn = nil
            end
            return
        end
        local hum = backshoot.target:FindFirstChild("Humanoid")
        if not hum or hum.Health <= 0 then
            local myChar = LocalPlayer.Character
            if myChar and myChar:FindFirstChild("HumanoidRootPart") and backshoot.origCFrame then
                myChar.HumanoidRootPart.CFrame = backshoot.origCFrame
            end
            backshoot.target = nil
            stopbs()
            if backshootCheckConn then
                backshootCheckConn:Disconnect()
                backshootCheckConn = nil
            end
        end
    end)
end
LocalPlayer.CharacterRemoving:Connect(function()
    stopbs()
    backshoot.target    = nil
    backshoot.origCFrame = nil
    if backshootCheckConn then
        backshootCheckConn:Disconnect()
        backshootCheckConn = nil
    end
end)
Players.PlayerRemoving:Connect(function(player)
    if backshoot.target and player.Character == backshoot.target then
        local myChar = LocalPlayer.Character
        if myChar and myChar:FindFirstChild("HumanoidRootPart") and backshoot.origCFrame then
            myChar.HumanoidRootPart.CFrame = backshoot.origCFrame
        end
        backshoot.target = nil
        stopbs()
        if backshootCheckConn then
            backshootCheckConn:Disconnect()
            backshootCheckConn = nil
        end
    end
end)
task.spawn(function()
    while true do
        task.wait(5)
        pcall(function()
            local cam = workspace.CurrentCamera
            if cam then
                for _, child in ipairs(cam:GetChildren()) do
                    if child:IsA("BillboardGui") and child.Name == "FortniteDamageNumber" then
                        if not child.Adornee or not child.Adornee.Parent then
                            child:Destroy()
                        end
                    end
                end
                if game:GetService("Workspace") and game:GetService("Workspace").Terrain then
                    local terrain = game:GetService("Workspace").Terrain
                    for _, child in ipairs(terrain:GetChildren()) do
                        if child:IsA("Attachment") then
                            local beams = child:FindFirstChildWhichIsA("Beam")
                            if not beams then
                                local allBeamsGone = true
                                for _, thing in ipairs(child.Parent:GetChildren()) do
                                    if thing:IsA("Beam") then
                                        allBeamsGone = false
                                        break
                                    end
                                end
                                if allBeamsGone then
                                    pcall(function() child:Destroy() end)
                                end
                            end
                        end
                    end
                end
            end
        end)
    end
end)
silenttab:AddToggle("SilentAim", {
    Text     = "開啟靜默自瞄",
    Default  = false,
    Callback = function(val)
        silentAim.enabled = val
        if not val then curtarget = nil end
    end
}):AddKeyPicker("SilentAimKey", {
    Text     = "靜默自瞄熱鍵",
    Default  = "None",
    Mode     = "Toggle",
    NoUI     = true,
    SyncToggleState = false,
    Callback = function(state)
        silentAim.enabled = state
        if not state then curtarget = nil end
    end
})
silenttab:AddToggle("BackshootToggle", {
    Text     = "開啟背後射擊",
    Default  = false,
    Callback = function(val)
        backshoot.enabled = val
        if val and backshoot.target then
            backshoot2()
            startBackshootMonitor()
        else
            stopbs()
            if backshoot.target and backshoot.origCFrame then
                local mc = LocalPlayer.Character
                if mc and mc:FindFirstChild("HumanoidRootPart") then
                    mc.HumanoidRootPart.CFrame = backshoot.origCFrame
                end
            end
            if backshootCheckConn then
                backshootCheckConn:Disconnect()
                backshootCheckConn = nil
            end
        end
    end
}):AddKeyPicker("SelectTargetKey", {
    Text     = "背後射擊熱鍵",
    Default  = "None",
    Mode     = "Toggle",
    NoUI     = true,
    SyncToggleState = false,
    Callback = function(state)
        if not state then return end
        local mc = LocalPlayer.Character
        if not mc or not mc:FindFirstChild("HumanoidRootPart") then return end
        if backshoot.target then
            if backshoot.origCFrame then mc.HumanoidRootPart.CFrame = backshoot.origCFrame end
            backshoot.target = nil
            stopbs()
            if backshootCheckConn then
                backshootCheckConn:Disconnect()
                backshootCheckConn = nil
            end
        else
            backshoot.target = closestplayerbs()
            if backshoot.target then
                backshoot.origCFrame = mc.HumanoidRootPart.CFrame
                if backshoot.enabled then backshoot2() end
                startBackshootMonitor()
            end
        end
    end
})
silenttab:AddToggle("AntiKatana", {
    Text     = "防太刀擋傷",
    Default  = false,
    Callback = function(val) antikatana = val end
})
silenttab:AddSlider("HitChance", {
    Text     = "命中機率",
    Default  = 100,
    Min      = 0,
    Max      = 100,
    Rounding = 0,
    Compact  = true,
    Callback = function(val) silentAim.hitChance = val end
})
