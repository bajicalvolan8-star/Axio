getgenv().uiLE = getgenv().uiLE or {}
if getgenv().uiLE.loading then return end
getgenv().uiLE.loading = true

getgenv().uiLE.le = getgenv().uiLE.le or loadstring(game:HttpGet("https://raw.githubusercontent.com/AAPVdev/scripts/refs/heads/main/LimbExtender.lua"))()

if getgenv().uiLE.gcontroller then 
    getgenv().uiLE.gcontroller:Destroy()
    getgenv().uiLE.gcontroller = nil 
end

getgenv().uiLE.gcontroller = getgenv().uiLE.le.new()
local ctrl = getgenv().uiLE.gcontroller

if getgenv().uiLE.uilibray then 
    getgenv().uiLE.uilibray:Destroy()
    getgenv().uiLE.uilibray = nil 
end

local LocalPlayer = game:GetService("Players").LocalPlayer

getgenv().RAYFIELD_SECURE = true
getgenv().RAYFIELD_ASSET_ID = 84895246331982
getgenv().uiLE.uilibray = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

local Rayfield = getgenv().uiLE.uilibray

local function getLodFlag(key, field)
    local t = ctrl:Get(key)
    return type(t) == "table" and t[field]
end

local function setLodFlag(key, field, value)
    local t = ctrl:Get(key)
    if type(t) ~= "table" then return end
    t[field] = value
    ctrl:Set(key, t)
end

local function construirAba(aba, layout)
    for _, item in ipairs(layout) do
        local t = item.type

        if t == "section" then
            aba:CreateSection(item.title)

        elseif t == "paragraph" then
            aba:CreateParagraph({ Title = item.title, Content = item.content })

        elseif t == "toggle" then
            aba:CreateToggle({
                Name = item.name,
                Flag = item.flag,
                CurrentValue = ctrl:Get(item.flag),
                Callback = function(v) ctrl:Set(item.flag, v) end,
            })

        elseif t == "slider" then
            aba:CreateSlider({
                Name = item.name,
                Flag = item.flag,
                CurrentValue = ctrl:Get(item.flag),
                Range = item.range,
                Increment = item.increment,
                Suffix = item.suffix or "",
                Callback = function(v) ctrl:Set(item.flag, v) end,
            })

        elseif t == "color" then
            aba:CreateColorPicker({
                Name = item.name,
                Flag = "ESPColor_" .. item.flag,
                Color = ctrl:Get(item.flag),
                Callback = function(v) ctrl:Set(item.flag, v) end,
            })
        end
    end
end

local CARREGANDO_SUBTLES = {
    "Que atualização é essa? Em plena economia?",
    "o especial chatgpt",
    "retórica racista em memes aqui",
    "Não voltaremos, não atualizaremos nos próximos 5 anos."
}

local Window = Rayfield:CreateWindow({
    Name = "AXIOS",
    Icon = 107904589783906,
    LoadingTitle = "AXIOS",
    LoadingSubtitle = CARREGANDO_SUBTLES[math.random(#CARREGANDO_SUBTLES)],
    Theme = "Default",
    DisableRayfieldPrompts = true,
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "LimbExtenderConfigs",
        FileName = "Configuração",
    },
})

local Tabs = {
    Limbs = Window:CreateTab("Membros", "box"), 
    ESP = Window:CreateTab("ESP", "eye"),
    Target = Window:CreateTab("Alvo", "target"),
    Themes = Window:CreateTab("Temas", "palette"),
}

Tabs.Limbs:CreateSection("Geral")

local modifyLimbsToggle = Tabs.Limbs:CreateToggle({
    Name = "Modificar Membros",
    Flag = "ModifyLimbs",
    CurrentValue = false,
    Callback = function(v) ctrl:Toggle(v) end,
})

construirAba(Tabs.Limbs, {
    { type = "section", title = "Objetivos" },
    { type = "toggle", name = "Players", flag = "PLAYER_ENABLED" },
    { type = "toggle", name = "NPCs", flag = "NPC_ENABLED" },

    { type = "section", title = "Filtros" },
    { type = "toggle", name = "Team Check", flag = "TEAM_CHECK" },
    { type = "toggle", name = "Verificação de Campo de Força", flag = "FORCEFIELD_CHECK" },

    { type = "section", title = "Aparência" },
    { type = "toggle", name = "Limb Collisions", flag = "LIMB_CAN_COLLIDE" },
    { type = "slider", name = "Transparência do Membro", flag = "LIMB_TRANSPARENCY", range = {0, 1}, increment = 0.1 },
    { type = "slider", name = "Limb Size", flag = "LIMB_SIZE", range = {5, 50}, increment = 0.5 },

    { type = "section", title = "Keybind" },
})

Tabs.Limbs:CreateKeybind({
    Name = "Alternar Atalho de Teclado",
    CurrentKeybind = "L",
    HoldToInteract = false,
    Flag = "AlternarTecla",
    Callback = function() modifyLimbsToggle:Set(not ctrl._running) end,
})

construirAba(Tabs.ESP, {
    { type = "section", title = "General" },
    { type = "toggle", name = "Enabled", flag = "ESP" },
    { type = "toggle", name = "Filtrar Player Local", flag = "ESP_FILTER_LOCAL" },

    { type = "section", title = "Elementos" },
    { type = "toggle", name = "2D Box", flag = "ESP_BOX" },
    { type = "toggle", name = "3D Box", flag = "ESP_BOX3D" },
    { type = "toggle", name = "Tracer", flag = "ESP_TRACER" },
    { type = "toggle", name = "Skeleton", flag = "ESP_SKELETON" },
    { type = "toggle", name = "Barra de Saúde", flag = "ESP_HEALTH" },
    { type = "toggle", name = "Label", flag = "ESP_LABEL" },
    { type = "toggle", name = "Off-Screen Arrow", flag = "ESP_OFFSCREEN_POINT" },

    { type = "section", title = "Colors" },
    { type = "color", name = "Box / Tracer", flag = "ESP_COLOR" },
    { type = "color", name = "3D Box", flag = "ESP_BOX3D_COLOR" },
    { type = "color", name = "Skeleton", flag = "ESP_SKELETON_COLOR" },
    { type = "color", name = "Saúde (Completa)", flag = "ESP_HEALTH_COLOR" },
    { type = "color", name = "Saúde (Vazio)", flag = "ESP_EMPTY_COLOR" },
    { type = "color", name = "Text", flag = "ESP_TEXT_COLOR" },

    { type = "section", title = "Text" },
    { type = "slider", name = "Tamanho do Texto", flag = "ESP_TEXT_SIZE", range = {8, 32}, increment = 1, suffix = "px" },

    { type = "section", title = "Limiares de Distância" },
    {
        type = "paragraph",
        title = "Nível de Detalhe (LOD)",
        content = "Alvos dentro da Distância Próxima usam o conjunto de recursos Próximo. O conjunto 'Between Near and Medium' utiliza o conjunto 'Medium'. Além da distância média até a distância máxima, utiliza-se o conjunto Longe. Configure cada conjunto nas seções abaixo."
    },
    { type = "slider", name = "Distância Próxima", flag = "ESP_NEAR_DISTANCE", range = {50, 500}, increment = 10, suffix = "st" },
    { type = "slider", name = "Medium Distance", flag = "ESP_MEDIUM_DISTANCE", range = {100, 1000}, increment = 10, suffix = "st" },
    { type = "slider", name = "Distância Máxima", flag = "ESP_MAX_DISTANCE", range = {100, 2000}, increment = 50, suffix = "st" },
})

local LOD_TIERS = {
    { label = "Características de curto alcance", key = "ESP_NEAR_FLAGS" },
    { label = "Recursos de médio alcance", key = "ESP_MEDIUM_FLAGS" },
    { label = "Recursos de longo alcance", key = "ESP_FAR_FLAGS" },
}

local LOD_FEATURES = {
    { nome = "Caixa 2D", campo = "Box" },
    { nome = "Caixa 3D", campo = "Box3D" },
    { nome = "Tracer", campo = "Tracer" },
    { nome = "Esqueleto", campo = "Skeleton" },
    { nome = "Barra de Saúde", campo = "Health" },
    { nome = "Rótulo", campo = "Label" },
}

for _, tier in ipairs(LOD_TIERS) do
    Tabs.ESP:CreateSection(tier.label)
    for _, recurso in ipairs(LOD_FEATURES) do
        local key, field = tier.key, recurso.campo
        Tabs.ESP:CreateToggle({
            Name = recurso.nome,
            Flag = key .. "_" .. field,
            CurrentValue = getLodFlag(key, field),
            Callback = function(v) setLodFlag(key, field, v) end,
        })
    end
end

construirAba(Tabs.ESP, {
    { type = "section", title = "Performance" },
    { type = "toggle", name = "Verificação de Oclusão", flag = "ESP_OCCLUSION" },
    { type = "slider", name = "Occlusion Frequency", flag = "ESP_OCCLUSION_FREQUENCY", range = {1, 20}, increment = 1, suffix = "frames" },
})

local targetLimbDropdown = Tabs.Target:CreateDropdown({
    Name = "Membro Alvo",
    Flag = "TARGET_LIMB",
    Options = {},
    CurrentOption = { ctrl:Get("TARGET_LIMB") or "" },
    MultipleOptions = false,
    Callback = function(opts) ctrl:Set("TARGET_LIMB", opts[1]) end,
})

local TEMAS = {
    "Default", "AmberGlow", "Amethyst", "Bloom",
    "DarkBlue", "Green", "Light", "Ocean", "Serenity",
}

Tabs.Themes:CreateDropdown({
    Name = "Tema Atual",
    Flag = "Tema Atual",
    MultipleOptions = false,
    Options = TEMAS,
    CurrentOption = { "Default" },
    Callback = function(opts) Rayfield:ModifyTheme(opts[1]) end,
})

Rayfield:LoadConfiguration()

local scannedLimbs = {}

local function registerLimb(nome)
    if not nome or table.find(scannedLimbs, nome) then return end
    table.insert(scannedLimbs, nome)
    table.sort(scannedLimbs)
    targetLimbDropdown:Refresh(scannedLimbs, true)
end

local function scanCharacter(character)
    if not character then return end
    character.ChildAdded:Connect(function(filho)
        if filho:IsA("BasePart") then registerLimb(filho.Name) end
    end)
    for _, filho in ipairs(character:GetChildren()) do
        if filho:IsA("BasePart") then registerLimb(filho.Name) end
    end
end

LocalPlayer.CharacterAdded:Connect(scanCharacter)
if LocalPlayer.Character then scanCharacter(LocalPlayer.Character) end

getgenv().uiLE.loading = false
