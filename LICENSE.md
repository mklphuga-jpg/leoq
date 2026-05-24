
--// Aura Hub Remastered

if game.CoreGui:FindFirstChild("AuraHub") then
    game.CoreGui.AuraHub:Destroy()
end

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local Lighting = game:GetService("Lighting")

local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()

--// States
local AutoShoot = false
local Noclip = false
local BoostFPS = false
local KillAura = false
local Fly = false
local AutoQ = false
local AutoE = false
local AutoR = false

local KillAuraRange = 15
local flyVelocity = nil
local flySpeed = 60

--// GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AuraHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = game.CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 460, 0, 420)
MainFrame.Position = UDim2.new(0.5, -230, 0.5, -210)
MainFrame.BackgroundColor3 = Color3.fromRGB(15,15,25)
MainFrame.BorderSizePixel = 0
MainFrame.Visible = true
MainFrame.Parent = ScreenGui

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0,12)

local Stroke = Instance.new("UIStroke")
Stroke.Color = Color3.fromRGB(170,0,255)
Stroke.Thickness = 2
Stroke.Parent = MainFrame

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1,0,0,50)
Title.BackgroundTransparency = 1
Title.Text = "AURA HUB"
Title.TextColor3 = Color3.fromRGB(255,80,255)
Title.TextScaled = true
Title.Font = Enum.Font.GothamBold
Title.Parent = MainFrame

local Close = Instance.new("TextButton")
Close.Size = UDim2.new(0,35,0,35)
Close.Position = UDim2.new(1,-40,0,8)
Close.BackgroundColor3 = Color3.fromRGB(200,0,0)
Close.Text = "✕"
Close.TextScaled = true
Close.TextColor3 = Color3.new(1,1,1)
Close.Parent = MainFrame

Instance.new("UICorner", Close).CornerRadius = UDim.new(0,8)

Close.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

local Scroll = Instance.new("ScrollingFrame")
Scroll.Size = UDim2.new(1,-20,1,-70)
Scroll.Position = UDim2.new(0,10,0,60)
Scroll.BackgroundTransparency = 1
Scroll.ScrollBarThickness = 4
Scroll.Parent = MainFrame

local List = Instance.new("UIListLayout")
List.Padding = UDim.new(0,6)
List.Parent = Scroll

List:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    Scroll.CanvasSize = UDim2.new(0,0,0,List.AbsoluteContentSize.Y + 10)
end)

--// Drag GUI
local dragging
local dragInput
local dragStart
local startPos

MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position

        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

MainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart

        MainFrame.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

--// Toggle Creator
local function CreateToggle(name, emoji, callback)
    local Btn = Instance.new("TextButton")
    Btn.Size = UDim2.new(1,-10,0,50)
    Btn.BackgroundColor3 = Color3.fromRGB(25,25,40)
    Btn.Text = ""
    Btn.Parent = Scroll

    Instance.new("UICorner", Btn).CornerRadius = UDim.new(0,8)

    local Em = Instance.new("TextLabel")
    Em.Size = UDim2.new(0,40,1,0)
    Em.BackgroundTransparency = 1
    Em.Text = emoji
    Em.TextSize = 28
    Em.Parent = Btn

    local Name = Instance.new("TextLabel")
    Name.Size = UDim2.new(0.6,0,1,0)
    Name.Position = UDim2.new(0,45,0,0)
    Name.BackgroundTransparency = 1
    Name.Text = name
    Name.TextScaled = true
    Name.Font = Enum.Font.GothamSemibold
    Name.TextColor3 = Color3.new(1,1,1)
    Name.TextXAlignment = Enum.TextXAlignment.Left
    Name.Parent = Btn

    local Status = Instance.new("TextLabel")
    Status.Size = UDim2.new(0,70,1,0)
    Status.Position = UDim2.new(1,-80,0,0)
    Status.BackgroundTransparency = 1
    Status.Text = "OFF"
    Status.TextScaled = true
    Status.Font = Enum.Font.GothamBold
    Status.TextColor3 = Color3.fromRGB(255,80,80)
    Status.Parent = Btn

    local enabled = false

    Btn.MouseButton1Click:Connect(function()
        enabled = not enabled

        if enabled then
            Status.Text = "ON"
            Status.TextColor3 = Color3.fromRGB(80,255,80)
            Btn.BackgroundColor3 = Color3.fromRGB(35,55,35)
        else
            Status.Text = "OFF"
            Status.TextColor3 = Color3.fromRGB(255,80,80)
            Btn.BackgroundColor3 = Color3.fromRGB(25,25,40)
        end

        callback(enabled)
    end)
end

--// Fly
local function ToggleFly(state)
    local character = LocalPlayer.Character
    if not character or not character:FindFirstChild("HumanoidRootPart") then
        return
    end

    if state then
        flyVelocity = Instance.new("BodyVelocity")
        flyVelocity.MaxForce = Vector3.new(999999,999999,999999)
        flyVelocity.Velocity = Vector3.zero
        flyVelocity.Parent = character.HumanoidRootPart
    else
        if flyVelocity then
            flyVelocity:Destroy()
            flyVelocity = nil
        end
    end
end

RunService.RenderStepped:Connect(function()
    if Fly and flyVelocity and LocalPlayer.Character then
        local humanoid = LocalPlayer.Character:FindFirstChild("Humanoid")

        if humanoid then
            local move = humanoid.MoveDirection * flySpeed
            local y = 0

            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
                y = flySpeed
            end

            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
                y = -flySpeed
            end

            flyVelocity.Velocity = Vector3.new(move.X,y,move.Z)
        end
    end
end)

--// Auto Shoot
task.spawn(function()
    while task.wait(0.08) do
        if AutoShoot then
            local character = LocalPlayer.Character

            if character then
                local tool = character:FindFirstChildOfClass("Tool")

                if tool then
                    pcall(function()
                        tool:Activate()
                    end)

                    VirtualInputManager:SendMouseButtonEvent(Mouse.X,Mouse.Y,0,true,game,0)
                    task.wait(0.03)
                    VirtualInputManager:SendMouseButtonEvent(Mouse.X,Mouse.Y,0,false,game,0)
                end
            end
        end
    end
end)

--// Auto Keys
local function AutoPress(key)
    VirtualInputManager:SendKeyEvent(true,key,false,game)
    task.wait(0.05)
    VirtualInputManager:SendKeyEvent(false,key,false,game)
end

task.spawn(function()
    while task.wait(0.7) do
        if AutoQ then
            AutoPress(Enum.KeyCode.Q)
        end
    end
end)

task.spawn(function()
    while task.wait(1) do
        if AutoE then
            AutoPress(Enum.KeyCode.E)
        end
    end
end)

task.spawn(function()
    while task.wait(3.5) do
        if AutoR then
            AutoPress(Enum.KeyCode.R)
        end
    end
end)

--// Kill Aura
task.spawn(function()
    while task.wait(0.15) do
        if KillAura and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then

            local root = LocalPlayer.Character.HumanoidRootPart.Position

            for _,plr in pairs(Players:GetPlayers()) do
                if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then

                    local dist = (plr.Character.HumanoidRootPart.Position - root).Magnitude

                    if dist <= KillAuraRange then
                        VirtualInputManager:SendMouseButtonEvent(Mouse.X,Mouse.Y,0,true,game,0)
                        task.wait(0.03)
                        VirtualInputManager:SendMouseButtonEvent(Mouse.X,Mouse.Y,0,false,game,0)
                    end
                end
            end
        end
    end
end)

--// Noclip
RunService.Stepped:Connect(function()
    if Noclip and LocalPlayer.Character then
        for _,part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)

--// FPS Boost
local boosted = false

task.spawn(function()
    while task.wait(2) do
        if BoostFPS and not boosted then
            boosted = true

            pcall(function()
                settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
                Lighting.GlobalShadows = false
            end)

            for _,v in pairs(game:GetDescendants()) do
                if v:IsA("ParticleEmitter")
                or v:IsA("Trail")
                or v:IsA("Smoke") then
                    v.Enabled = false
                end
            end
        end
    end
end)

--// Toggles
CreateToggle("Auto Shoot","🔫",function(v)
    AutoShoot = v
end)

CreateToggle("Auto Q","🌌",function(v)
    AutoQ = v
end)

CreateToggle("Auto E","🔥",function(v)
    AutoE = v
end)

CreateToggle("Auto R","👻",function(v)
    AutoR = v
end)

CreateToggle("Noclip","👻",function(v)
    Noclip = v
end)

CreateToggle("Kill Aura","⚔️",function(v)
    KillAura = v
end)

CreateToggle("Fly","🕊️",function(v)
    Fly = v
    ToggleFly(v)
end)

CreateToggle("Boost FPS","🚀",function(v)
    BoostFPS = v
end)

--// Open GUI
UserInputService.InputBegan:Connect(function(input,gp)
    if gp then return end

    if input.KeyCode == Enum.KeyCode.G then
        MainFrame.Visible = not MainFrame.Visible
    end
end)

print("✅ Aura Hub Remastered Loaded | Press G")
