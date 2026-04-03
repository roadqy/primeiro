--[[
    RoadScripts - Aimbot Profissional v2.0
    Desenvolvido para Roblox com interface glassmorphism moderna
    Features: ESP, Infinite Jump, TP Tool, Keybinds Customizáveis, Anti-Log
--]]

-- ANTI-LOG (Remove logs de detecção)
local function antiLog()
    local oldWrite = writefile or (syn and syn.writefile) or nil
    local oldAppend = appendfile or (syn and syn.appendfile) or nil
    
    if oldWrite then
        writefile = function(file, content, ...)
            if not string.find(file, "RoadScripts") then
                return oldWrite(file, content, ...)
            end
        end
    end
    
    if oldAppend then
        appendfile = function(file, content, ...)
            if not string.find(file, "RoadScripts") then
                return oldAppend(file, content, ...)
            end
        end
    end
    
    -- Limpar console de possíveis logs
    if game:GetService("LogService") then
        game:GetService("LogService"):OnLogIncoming = function() end
    end
end
antiLog()

-- Variáveis globais
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local TweenService = game:GetService("TweenService")

-- Configurações do aimbot
local aimbotActive = false
local aimbotMode = "Desativado" -- "Cabeca", "Corpo", "Desativado"
local fovRadius = 120
local smoothing = 0.3
local fovCircle = nil
local dragging = false
local dragInput = nil
local dragStart = nil
local startPos = nil
local menuVisible = true
local menuKeybind = "F" -- Tecla padrão para abrir/fechar menu
local aimbotKeybind = "F" -- Tecla padrão para aimbot
local aimbotToggleMode = false -- Se aimbot deve ser alternado ou momentâneo
local useCustomAimbotKey = false
local fovVisible = true
local ignoreTeam = false

-- Configurações de cores
local fovColor = Color3.fromRGB(255, 0, 0)
local espColor = Color3.fromRGB(0, 255, 0)
local espLineColor = Color3.fromRGB(0, 255, 0)

-- Configurações ESP
local espEnabled = false
local espLineEnabled = false
local espBoxEnabled = true
local espNameEnabled = true
local espDistanceEnabled = true

-- Configurações Infinite Jump
local infiniteJumpEnabled = false
local infiniteJumpActive = false

-- Configurações TP Tool
local tptoolEnabled = false
local targetPosition = nil
local selectingTarget = false

-- Keybinds personalizáveis
local keybinds = {
    menu = "F",
    aimbot = "F",
    aimbotToggle = "F",
    esp = "RightAlt"
}

local keyMapping = {
    ["F"] = Enum.KeyCode.F,
    ["RightAlt"] = Enum.KeyCode.RightAlt,
    ["LeftAlt"] = Enum.KeyCode.LeftAlt,
    ["RightMouse"] = Enum.UserInputType.MouseButton2,
    ["LeftMouse"] = Enum.UserInputType.MouseButton1,
    ["MiddleMouse"] = Enum.UserInputType.MouseButton3,
    ["Q"] = Enum.KeyCode.Q,
    ["E"] = Enum.KeyCode.E,
    ["R"] = Enum.KeyCode.R,
    ["T"] = Enum.KeyCode.T,
    ["Y"] = Enum.KeyCode.Y,
    ["G"] = Enum.KeyCode.G,
    ["H"] = Enum.KeyCode.H,
    ["Z"] = Enum.KeyCode.Z,
    ["X"] = Enum.KeyCode.X,
    ["C"] = Enum.KeyCode.C,
    ["V"] = Enum.KeyCode.V,
    ["B"] = Enum.KeyCode.B
}

-- Interface gráfica principal
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RoadScriptsGUI"
screenGui.Parent = game:GetService("CoreGui")
screenGui.Enabled = menuVisible

-- Frame principal com efeito glassmorphism
local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 450, 0, 600)
mainFrame.Position = UDim2.new(0.5, -225, 0.5, -300)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
mainFrame.BackgroundTransparency = 0.1
mainFrame.BorderSizePixel = 0
mainFrame.ClipsDescendants = true
mainFrame.Parent = screenGui

-- Efeito de vidro fosco (glassmorphism)
local blurEffect = Instance.new("BlurEffect")
blurEffect.Size = 10
blurEffect.Parent = mainFrame

local cornerRadius = Instance.new("UICorner")
cornerRadius.CornerRadius = UDim.new(0, 16)
cornerRadius.Parent = mainFrame

-- Sombra
local shadow = Instance.new("ImageLabel")
shadow.Image = "rbxassetid://1316045217"
shadow.ScaleType = Enum.ScaleType.Slice
shadow.SliceCenter = Rect.new(10, 10, 10, 10)
shadow.Size = UDim2.new(1, 20, 1, 20)
shadow.Position = UDim2.new(0, -10, 0, -10)
shadow.BackgroundTransparency = 1
shadow.ZIndex = 0
shadow.Parent = mainFrame

-- Barra de título arrastável
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 50)
titleBar.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
titleBar.BackgroundTransparency = 0.2
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame

local titleBarCorner = Instance.new("UICorner")
titleBarCorner.CornerRadius = UDim.new(0, 16)
titleBarCorner.Parent = titleBar

-- Título com brilho
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 1, 0)
title.BackgroundTransparency = 1
title.Text = "RoadScripts PRO v2.0"
title.TextColor3 = Color3.fromRGB(0, 200, 255)
title.TextScaled = false
title.Font = Enum.Font.GothamBold
title.TextSize = 24
title.TextStrokeTransparency = 0.3
title.TextStrokeColor3 = Color3.fromRGB(0, 100, 150)
title.Parent = titleBar

-- Botão fechar
local closeButton = Instance.new("TextButton")
closeButton.Size = UDim2.new(0, 35, 0, 35)
closeButton.Position = UDim2.new(1, -45, 0, 8)
closeButton.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
closeButton.BackgroundTransparency = 0.2
closeButton.Text = "✕"
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.TextSize = 20
closeButton.Font = Enum.Font.GothamBold
closeButton.BorderSizePixel = 0
closeButton.Parent = titleBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 8)
closeCorner.Parent = closeButton

-- Sistema de abas
local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(1, 0, 0, 40)
tabBar.Position = UDim2.new(0, 0, 0, 50)
tabBar.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
tabBar.BackgroundTransparency = 0.3
tabBar.BorderSizePixel = 0
tabBar.Parent = mainFrame

local aimbotTab = Instance.new("TextButton")
aimbotTab.Size = UDim2.new(0, 100, 1, 0)
aimbotTab.Position = UDim2.new(0, 0, 0, 0)
aimbotTab.BackgroundColor3 = Color3.fromRGB(0, 150, 200)
aimbotTab.BackgroundTransparency = 0.5
aimbotTab.Text = "Aimbot"
aimbotTab.TextColor3 = Color3.fromRGB(255, 255, 255)
aimbotTab.TextSize = 14
aimbotTab.Font = Enum.Font.GothamBold
aimbotTab.BorderSizePixel = 0
aimbotTab.Parent = tabBar

local espTab = Instance.new("TextButton")
espTab.Size = UDim2.new(0, 100, 1, 0)
espTab.Position = UDim2.new(0, 105, 0, 0)
espTab.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
espTab.BackgroundTransparency = 0.5
espTab.Text = "ESP"
espTab.TextColor3 = Color3.fromRGB(200, 200, 200)
espTab.TextSize = 14
espTab.Font = Enum.Font.GothamBold
espTab.BorderSizePixel = 0
espTab.Parent = tabBar

local movementTab = Instance.new("TextButton")
movementTab.Size = UDim2.new(0, 120, 1, 0)
movementTab.Position = UDim2.new(0, 210, 0, 0)
movementTab.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
movementTab.BackgroundTransparency = 0.5
movementTab.Text = "Movement"
movementTab.TextColor3 = Color3.fromRGB(200, 200, 200)
movementTab.TextSize = 14
movementTab.Font = Enum.Font.GothamBold
movementTab.BorderSizePixel = 0
movementTab.Parent = tabBar

local settingsTab = Instance.new("TextButton")
settingsTab.Size = UDim2.new(0, 110, 1, 0)
settingsTab.Position = UDim2.new(0, 335, 0, 0)
settingsTab.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
settingsTab.BackgroundTransparency = 0.5
settingsTab.Text = "Settings"
settingsTab.TextColor3 = Color3.fromRGB(200, 200, 200)
settingsTab.TextSize = 14
settingsTab.Font = Enum.Font.GothamBold
settingsTab.BorderSizePixel = 0
settingsTab.Parent = tabBar

-- Conteúdo das abas
local contentContainer = Instance.new("Frame")
contentContainer.Size = UDim2.new(1, -20, 1, -110)
contentContainer.Position = UDim2.new(0, 10, 0, 100)
contentContainer.BackgroundTransparency = 1
contentContainer.Parent = mainFrame

-- ABA AIMBOT
local aimbotContent = Instance.new("ScrollingFrame")
aimbotContent.Size = UDim2.new(1, 0, 1, 0)
aimbotContent.BackgroundTransparency = 1
aimbotContent.ScrollBarThickness = 6
aimbotContent.CanvasSize = UDim2.new(0, 0, 0, 500)
aimbotContent.Parent = contentContainer

-- Slider FOV
local fovLabel = Instance.new("TextLabel")
fovLabel.Size = UDim2.new(1, 0, 0, 25)
fovLabel.Position = UDim2.new(0, 0, 0, 0)
fovLabel.BackgroundTransparency = 1
fovLabel.Text = "Tamanho do FOV"
fovLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
fovLabel.TextSize = 14
fovLabel.Font = Enum.Font.Gotham
fovLabel.TextXAlignment = Enum.TextXAlignment.Left
fovLabel.Parent = aimbotContent

local fovValue = Instance.new("TextLabel")
fovValue.Size = UDim2.new(0, 50, 0, 25)
fovValue.Position = UDim2.new(1, -60, 0, 0)
fovValue.BackgroundTransparency = 1
fovValue.Text = "120 px"
fovValue.TextColor3 = Color3.fromRGB(0, 200, 255)
fovValue.TextSize = 14
fovValue.Font = Enum.Font.GothamBold
fovValue.TextXAlignment = Enum.TextXAlignment.Right
fovValue.Parent = aimbotContent

local fovSlider = Instance.new("Frame")
fovSlider.Size = UDim2.new(1, 0, 0, 4)
fovSlider.Position = UDim2.new(0, 0, 0, 30)
fovSlider.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
fovSlider.BorderSizePixel = 0
fovSlider.Parent = aimbotContent

local fovSliderCorner = Instance.new("UICorner")
fovSliderCorner.CornerRadius = UDim.new(0, 2)
fovSliderCorner.Parent = fovSlider

local fovFill = Instance.new("Frame")
fovFill.Size = UDim2.new(120/300, 0, 1, 0)
fovFill.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
fovFill.BorderSizePixel = 0
fovFill.Parent = fovSlider

local fovFillCorner = Instance.new("UICorner")
fovFillCorner.CornerRadius = UDim.new(0, 2)
fovFillCorner.Parent = fovFill

local fovGrip = Instance.new("TextButton")
fovGrip.Size = UDim2.new(0, 16, 0, 16)
fovGrip.Position = UDim2.new(120/300, -8, 0, -6)
fovGrip.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
fovGrip.Text = ""
fovGrip.BorderSizePixel = 0
fovGrip.Parent = fovSlider

local fovGripCorner = Instance.new("UICorner")
fovGripCorner.CornerRadius = UDim.new(1, 0)
fovGripCorner.Parent = fovGrip

-- Smoothing
local smoothLabel = Instance.new("TextLabel")
smoothLabel.Size = UDim2.new(1, 0, 0, 25)
smoothLabel.Position = UDim2.new(0, 0, 0, 50)
smoothLabel.BackgroundTransparency = 1
smoothLabel.Text = "Smoothing (Suavidade)"
smoothLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
smoothLabel.TextSize = 14
smoothLabel.Font = Enum.Font.Gotham
smoothLabel.TextXAlignment = Enum.TextXAlignment.Left
smoothLabel.Parent = aimbotContent

local smoothBox = Instance.new("TextBox")
smoothBox.Size = UDim2.new(1, 0, 0, 35)
smoothBox.Position = UDim2.new(0, 0, 0, 78)
smoothBox.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
smoothBox.BackgroundTransparency = 0.3
smoothBox.Text = "0.3"
smoothBox.TextColor3 = Color3.fromRGB(255, 255, 255)
smoothBox.TextSize = 14
smoothBox.Font = Enum.Font.Gotham
smoothBox.PlaceholderText = "0.1 - 1.0"
smoothBox.Parent = aimbotContent

local smoothBoxCorner = Instance.new("UICorner")
smoothBoxCorner.CornerRadius = UDim.new(0, 6)
smoothBoxCorner.Parent = smoothBox

-- Botão FOV Visível/Invisível
local fovVisibilityButton = Instance.new("TextButton")
fovVisibilityButton.Size = UDim2.new(1, 0, 0, 35)
fovVisibilityButton.Position = UDim2.new(0, 0, 0, 130)
fovVisibilityButton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
fovVisibilityButton.Text = "FOV: Visível"
fovVisibilityButton.TextColor3 = Color3.fromRGB(255, 255, 255)
fovVisibilityButton.TextSize = 14
fovVisibilityButton.Font = Enum.Font.GothamBold
fovVisibilityButton.BorderSizePixel = 0
fovVisibilityButton.Parent = aimbotContent

local fovVisCorner = Instance.new("UICorner")
fovVisCorner.CornerRadius = UDim.new(0, 6)
fovVisCorner.Parent = fovVisibilityButton

-- Personalizar cor do FOV
local fovColorLabel = Instance.new("TextLabel")
fovColorLabel.Size = UDim2.new(1, 0, 0, 25)
fovColorLabel.Position = UDim2.new(0, 0, 0, 180)
fovColorLabel.BackgroundTransparency = 1
fovColorLabel.Text = "Cor do FOV"
fovColorLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
fovColorLabel.TextSize = 14
fovColorLabel.Font = Enum.Font.Gotham
fovColorLabel.TextXAlignment = Enum.TextXAlignment.Left
fovColorLabel.Parent = aimbotContent

local fovColorPreview = Instance.new("Frame")
fovColorPreview.Size = UDim2.new(0, 30, 0, 30)
fovColorPreview.Position = UDim2.new(1, -40, 0, 178)
fovColorPreview.BackgroundColor3 = fovColor
fovColorPreview.BorderSizePixel = 0
fovColorPreview.Parent = aimbotContent

local fovColorPreviewCorner = Instance.new("UICorner")
fovColorPreviewCorner.CornerRadius = UDim.new(0, 6)
fovColorPreviewCorner.Parent = fovColorPreview

local fovColorPicker = Instance.new("TextBox")
fovColorPicker.Size = UDim2.new(1, -50, 0, 35)
fovColorPicker.Position = UDim2.new(0, 0, 0, 210)
fovColorPicker.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
fovColorPicker.BackgroundTransparency = 0.3
fovColorPicker.Text = "255,0,0"
fovColorPicker.TextColor3 = Color3.fromRGB(255, 255, 255)
fovColorPicker.TextSize = 14
fovColorPicker.Font = Enum.Font.Gotham
fovColorPicker.PlaceholderText = "R,G,B (0-255)"
fovColorPicker.Parent = aimbotContent

local fovColorCorner = Instance.new("UICorner")
fovColorCorner.CornerRadius = UDim.new(0, 6)
fovColorCorner.Parent = fovColorPicker

-- Ignorar time/aliados
local ignoreTeamButton = Instance.new("TextButton")
ignoreTeamButton.Size = UDim2.new(1, 0, 0, 35)
ignoreTeamButton.Position = UDim2.new(0, 0, 0, 260)
ignoreTeamButton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
ignoreTeamButton.Text = "Ignorar Time: OFF"
ignoreTeamButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ignoreTeamButton.TextSize = 14
ignoreTeamButton.Font = Enum.Font.GothamBold
ignoreTeamButton.BorderSizePixel = 0
ignoreTeamButton.Parent = aimbotContent

local ignoreTeamCorner = Instance.new("UICorner")
ignoreTeamCorner.CornerRadius = UDim.new(0, 6)
ignoreTeamCorner.Parent = ignoreTeamButton

-- Keybind Aimbot
local aimbotKeyLabel = Instance.new("TextLabel")
aimbotKeyLabel.Size = UDim2.new(1, 0, 0, 25)
aimbotKeyLabel.Position = UDim2.new(0, 0, 0, 310)
aimbotKeyLabel.BackgroundTransparency = 1
aimbotKeyLabel.Text = "Keybind do Aimbot (Atual: F)"
aimbotKeyLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
aimbotKeyLabel.TextSize = 14
aimbotKeyLabel.Font = Enum.Font.Gotham
aimbotKeyLabel.TextXAlignment = Enum.TextXAlignment.Left
aimbotKeyLabel.Parent = aimbotContent

local aimbotKeyButton = Instance.new("TextButton")
aimbotKeyButton.Size = UDim2.new(0, 100, 0, 35)
aimbotKeyButton.Position = UDim2.new(1, -110, 0, 305)
aimbotKeyButton.BackgroundColor3 = Color3.fromRGB(0, 150, 200)
aimbotKeyButton.Text = "F"
aimbotKeyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
aimbotKeyButton.TextSize = 14
aimbotKeyButton.Font = Enum.Font.GothamBold
aimbotKeyButton.BorderSizePixel = 0
aimbotKeyButton.Parent = aimbotContent

local aimbotKeyCorner = Instance.new("UICorner")
aimbotKeyCorner.CornerRadius = UDim.new(0, 6)
aimbotKeyCorner.Parent = aimbotKeyButton

-- Botões Aimbot
local aimbotButtonsFrame = Instance.new("Frame")
aimbotButtonsFrame.Size = UDim2.new(1, 0, 0, 120)
aimbotButtonsFrame.Position = UDim2.new(0, 0, 0, 360)
aimbotButtonsFrame.BackgroundTransparency = 1
aimbotButtonsFrame.Parent = aimbotContent

local headButton = Instance.new("TextButton")
headButton.Size = UDim2.new(1, 0, 0, 35)
headButton.Position = UDim2.new(0, 0, 0, 0)
headButton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
headButton.Text = "Aimbot (Cabeça)"
headButton.TextColor3 = Color3.fromRGB(255, 255, 255)
headButton.TextSize = 14
headButton.Font = Enum.Font.GothamBold
headButton.BorderSizePixel = 0
headButton.Parent = aimbotButtonsFrame

local headCorner = Instance.new("UICorner")
headCorner.CornerRadius = UDim.new(0, 6)
headCorner.Parent = headButton

local bodyButton = Instance.new("TextButton")
bodyButton.Size = UDim2.new(1, 0, 0, 35)
bodyButton.Position = UDim2.new(0, 0, 0, 42)
bodyButton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
bodyButton.Text = "Aimbot (Corpo)"
bodyButton.TextColor3 = Color3.fromRGB(255, 255, 255)
bodyButton.TextSize = 14
bodyButton.Font = Enum.Font.GothamBold
bodyButton.BorderSizePixel = 0
bodyButton.Parent = aimbotButtonsFrame

local bodyCorner = Instance.new("UICorner")
bodyCorner.CornerRadius = UDim.new(0, 6)
bodyCorner.Parent = bodyButton

local disableButton = Instance.new("TextButton")
disableButton.Size = UDim2.new(1, 0, 0, 35)
disableButton.Position = UDim2.new(0, 0, 0, 84)
disableButton.BackgroundColor3 = Color3.fromRGB(60, 40, 40)
disableButton.Text = "Desativar Aimbot"
disableButton.TextColor3 = Color3.fromRGB(255, 100, 100)
disableButton.TextSize = 14
disableButton.Font = Enum.Font.GothamBold
disableButton.BorderSizePixel = 0
disableButton.Parent = aimbotButtonsFrame

local disableCorner = Instance.new("UICorner")
disableCorner.CornerRadius = UDim.new(0, 6)
disableCorner.Parent = disableButton

-- Indicador de status
local statusLabel = Instance.new("TextLabel")
statusLabel.Size = UDim2.new(1, 0, 0, 30)
statusLabel.Position = UDim2.new(0, 0, 1, -35)
statusLabel.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
statusLabel.BackgroundTransparency = 0.5
statusLabel.Text = "Modo: Desativado"
statusLabel.TextColor3 = Color3.fromRGB(255, 100, 100)
statusLabel.TextSize = 13
statusLabel.Font = Enum.Font.Gotham
statusLabel.Parent = aimbotContent

local statusCorner = Instance.new("UICorner")
statusCorner.CornerRadius = UDim.new(0, 6)
statusCorner.Parent = statusLabel

-- ABA ESP
local espContent = Instance.new("ScrollingFrame")
espContent.Size = UDim2.new(1, 0, 1, 0)
espContent.BackgroundTransparency = 1
espContent.ScrollBarThickness = 6
espContent.CanvasSize = UDim2.new(0, 0, 0, 500)
espContent.Visible = false
espContent.Parent = contentContainer

-- Interruptor ESP
local espToggle = Instance.new("TextButton")
espToggle.Size = UDim2.new(1, 0, 0, 45)
espToggle.Position = UDim2.new(0, 0, 0, 10)
espToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
espToggle.Text = "ESP: DESATIVADO"
espToggle.TextColor3 = Color3.fromRGB(255, 100, 100)
espToggle.TextSize = 16
espToggle.Font = Enum.Font.GothamBold
espToggle.BorderSizePixel = 0
espToggle.Parent = espContent

local espToggleCorner = Instance.new("UICorner")
espToggleCorner.CornerRadius = UDim.new(0, 8)
espToggleCorner.Parent = espToggle

-- ESP Linha
local espLineToggle = Instance.new("TextButton")
espLineToggle.Size = UDim2.new(1, 0, 0, 40)
espLineToggle.Position = UDim2.new(0, 0, 0, 65)
espLineToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
espLineToggle.Text = "ESP Linha: OFF"
espLineToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
espLineToggle.TextSize = 14
espLineToggle.Font = Enum.Font.GothamBold
espLineToggle.BorderSizePixel = 0
espLineToggle.Parent = espContent

local espLineCorner = Instance.new("UICorner")
espLineCorner.CornerRadius = UDim.new(0, 6)
espLineCorner.Parent = espLineToggle

-- ESP Box
local espBoxToggle = Instance.new("TextButton")
espBoxToggle.Size = UDim2.new(1, 0, 0, 40)
espBoxToggle.Position = UDim2.new(0, 0, 0, 115)
espBoxToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
espBoxToggle.Text = "ESP Box: ON"
espBoxToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
espBoxToggle.TextSize = 14
espBoxToggle.Font = Enum.Font.GothamBold
espBoxToggle.BorderSizePixel = 0
espBoxToggle.Parent = espContent

local espBoxCorner = Instance.new("UICorner")
espBoxCorner.CornerRadius = UDim.new(0, 6)
espBoxCorner.Parent = espBoxToggle

-- ESP Nome
local espNameToggle = Instance.new("TextButton")
espNameToggle.Size = UDim2.new(1, 0, 0, 40)
espNameToggle.Position = UDim2.new(0, 0, 0, 165)
espNameToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
espNameToggle.Text = "ESP Nome: ON"
espNameToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
espNameToggle.TextSize = 14
espNameToggle.Font = Enum.Font.GothamBold
espNameToggle.BorderSizePixel = 0
espNameToggle.Parent = espContent

local espNameCorner = Instance.new("UICorner")
espNameCorner.CornerRadius = UDim.new(0, 6)
espNameCorner.Parent = espNameToggle

-- ESP Distância
local espDistanceToggle = Instance.new("TextButton")
espDistanceToggle.Size = UDim2.new(1, 0, 0, 40)
espDistanceToggle.Position = UDim2.new(0, 0, 0, 215)
espDistanceToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
espDistanceToggle.Text = "ESP Distância: ON"
espDistanceToggle.TextColor3 = Color3.fromRGB(255, 255, 255)
espDistanceToggle.TextSize = 14
espDistanceToggle.Font = Enum.Font.GothamBold
espDistanceToggle.BorderSizePixel = 0
espDistanceToggle.Parent = espContent

local espDistanceCorner = Instance.new("UICorner")
espDistanceCorner.CornerRadius = UDim.new(0, 6)
espDistanceCorner.Parent = espDistanceToggle

-- Cor do ESP
local espColorLabel = Instance.new("TextLabel")
espColorLabel.Size = UDim2.new(1, 0, 0, 25)
espColorLabel.Position = UDim2.new(0, 0, 0, 270)
espColorLabel.BackgroundTransparency = 1
espColorLabel.Text = "Cor do ESP"
espColorLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
espColorLabel.TextSize = 14
espColorLabel.Font = Enum.Font.Gotham
espColorLabel.TextXAlignment = Enum.TextXAlignment.Left
espColorLabel.Parent = espContent

local espColorPreview = Instance.new("Frame")
espColorPreview.Size = UDim2.new(0, 30, 0, 30)
espColorPreview.Position = UDim2.new(1, -40, 0, 268)
espColorPreview.BackgroundColor3 = espColor
espColorPreview.BorderSizePixel = 0
espColorPreview.Parent = espContent

local espColorPreviewCorner = Instance.new("UICorner")
espColorPreviewCorner.CornerRadius = UDim.new(0, 6)
espColorPreviewCorner.Parent = espColorPreview

local espColorPicker = Instance.new("TextBox")
espColorPicker.Size = UDim2.new(1, -50, 0, 35)
espColorPicker.Position = UDim2.new(0, 0, 0, 300)
espColorPicker.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
espColorPicker.BackgroundTransparency = 0.3
espColorPicker.Text = "0,255,0"
espColorPicker.TextColor3 = Color3.fromRGB(255, 255, 255)
espColorPicker.TextSize = 14
espColorPicker.Font = Enum.Font.Gotham
espColorPicker.PlaceholderText = "R,G,B (0-255)"
espColorPicker.Parent = espContent

local espColorCorner = Instance.new("UICorner")
espColorCorner.CornerRadius = UDim.new(0, 6)
espColorCorner.Parent = espColorPicker

-- Cor da Linha ESP
local espLineColorLabel = Instance.new("TextLabel")
espLineColorLabel.Size = UDim2.new(1, 0, 0, 25)
espLineColorLabel.Position = UDim2.new(0, 0, 0, 350)
espLineColorLabel.BackgroundTransparency = 1
espLineColorLabel.Text = "Cor da Linha ESP"
espLineColorLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
espLineColorLabel.TextSize = 14
espLineColorLabel.Font = Enum.Font.Gotham
espLineColorLabel.TextXAlignment = Enum.TextXAlignment.Left
espLineColorLabel.Parent = espContent

local espLineColorPreview = Instance.new("Frame")
espLineColorPreview.Size = UDim2.new(0, 30, 0, 30)
espLineColorPreview.Position = UDim2.new(1, -40, 0, 348)
espLineColorPreview.BackgroundColor3 = espLineColor
espLineColorPreview.BorderSizePixel = 0
espLineColorPreview.Parent = espContent

local espLineColorPreviewCorner = Instance.new("UICorner")
espLineColorPreviewCorner.CornerRadius = UDim.new(0, 6)
espLineColorPreviewCorner.Parent = espLineColorPreview

local espLineColorPicker = Instance.new("TextBox")
espLineColorPicker.Size = UDim2.new(1, -50, 0, 35)
espLineColorPicker.Position = UDim2.new(0, 0, 0, 380)
espLineColorPicker.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
espLineColorPicker.BackgroundTransparency = 0.3
espLineColorPicker.Text = "0,255,0"
espLineColorPicker.TextColor3 = Color3.fromRGB(255, 255, 255)
espLineColorPicker.TextSize = 14
espLineColorPicker.Font = Enum.Font.Gotham
espLineColorPicker.PlaceholderText = "R,G,B (0-255)"
espLineColorPicker.Parent = espContent

local espLineColorCorner = Instance.new("UICorner")
espLineColorCorner.CornerRadius = UDim.new(0, 6)
espLineColorCorner.Parent = espLineColorPicker

-- ABA MOVEMENT
local movementContent = Instance.new("ScrollingFrame")
movementContent.Size = UDim2.new(1, 0, 1, 0)
movementContent.BackgroundTransparency = 1
movementContent.ScrollBarThickness = 6
movementContent.CanvasSize = UDim2.new(0, 0, 0, 400)
movementContent.Visible = false
movementContent.Parent = contentContainer

-- Infinite Jump
local infiniteJumpToggle = Instance.new("TextButton")
infiniteJumpToggle.Size = UDim2.new(1, 0, 0, 50)
infiniteJumpToggle.Position = UDim2.new(0, 0, 0, 10)
infiniteJumpToggle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
infiniteJumpToggle.Text = "Infinite Jump: OFF"
infiniteJumpToggle.TextColor3 = Color3.fromRGB(255, 100, 100)
infiniteJumpToggle.TextSize = 16
infiniteJumpToggle.Font = Enum.Font.GothamBold
infiniteJumpToggle.BorderSizePixel = 0
infiniteJumpToggle.Parent = movementContent

local infiniteJumpCorner = Instance.new("UICorner")
infiniteJumpCorner.CornerRadius = UDim.new(0, 8)
infiniteJumpCorner.Parent = infiniteJump
