- Anas Script
-- Mobile UI Demo

local Players = game:GetService("Players")
local Player = Players.LocalPlayer

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AnasScript"
ScreenGui.ResetOnSpawn = false

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 300, 0, 390)
Main.Position = UDim2.new(0.5, -150, 0.5, -195)
Main.BackgroundColor3 = Color3.fromRGB(25, 28, 38)
Main.Parent = ScreenGui

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 14)
Corner.Parent = Main

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 55)
Title.BackgroundTransparency = 1
Title.Text = "Anas Script"
Title.TextColor3 = Color3.fromRGB(0, 255, 150)
Title.TextSize = 25
Title.Font = Enum.Font.GothamBold
Title.Parent = Main

local function CreateButton(name, y, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(0.88, 0, 0, 42)
    Button.Position = UDim2.new(0.06, 0, 0, y)
    Button.BackgroundColor3 = Color3.fromRGB(42, 48, 62)
    Button.TextColor3 = Color3.new(1,1,1)
    Button.TextSize = 16
    Button.Font = Enum.Font.GothamBold
    Button.Text = name
    Button.Parent = Main

    local C = Instance.new("UICorner")
    C.CornerRadius = UDim.new(0, 9)
    C.Parent = Button

    Button.MouseButton1Click:Connect(callback)
end

CreateButton("🎣 الصيد", 70, function()
    print("Fishing Menu")
end)

CreateButton("🛒 البقالة", 120, function()
    print("Grocery Menu")
end)

CreateButton("📊 الإحصائيات", 170, function()
    print("Live Stats")
end)

CreateButton("⚙️ الإعدادات", 220, function()
    print("Settings")
end)

CreateButton("❌ إغلاق", 290, function()
    ScreenGui:Destroy()
end)

ScreenGui.Parent = Player:WaitForChild("PlayerGui")
