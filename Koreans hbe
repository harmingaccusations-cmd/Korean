-- SERVICES
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local SoundService = game:GetService("SoundService")
local Debris = game:GetService("Debris")

-- BLUR
local blur = Instance.new("BlurEffect", Lighting)
TweenService:Create(blur, TweenInfo.new(.4), {Size = 20}):Play()

-- GUI
local gui = Instance.new("ScreenGui", game.CoreGui)
gui.IgnoreGuiInset = true

-- PREMIUM ANIMATED BACKGROUND
local bg = Instance.new("Frame", gui)
bg.AnchorPoint = Vector2.new(.5,.5)
bg.Position = UDim2.new(.5,0,.5,0)
bg.Size = UDim2.new(1,0,1,0)
bg.BackgroundTransparency = 0.8
bg.BorderSizePixel = 0

-- Gradient
local gradient = Instance.new("UIGradient", bg)
gradient.Rotation = 0
gradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(20,20,30)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(35,35,55)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(20,20,30)),
}

-- Animate gradient rotation
task.spawn(function()
    while bg.Parent do
        gradient.Rotation = (gradient.Rotation + 0.5) % 360
        RunService.RenderStepped:Wait()
    end
end)

-- MAIN FRAME
local frame = Instance.new("Frame", gui)
frame.AnchorPoint = Vector2.new(.5,.5)
frame.Position = UDim2.new(.5,0,.5,0)
frame.Size = UDim2.new(0,0,0,0)
frame.BackgroundColor3 = Color3.fromRGB(15,15,15)
frame.BackgroundTransparency = 0.6
frame.ClipsDescendants = true

-- FRAME STROKE
local stroke = Instance.new("UIStroke", frame)
stroke.Color = Color3.fromRGB(120,140,255)
stroke.Thickness = 2
stroke.Transparency = 1

-- ROTATING LOGO
local logo = Instance.new("ImageLabel", frame)
logo.Size = UDim2.new(0,36,0,36)
logo.Position = UDim2.new(0,28,0,26)
logo.BackgroundTransparency = 1
logo.Image = "rbxassetid://107904589783906"
logo.AnchorPoint = Vector2.new(0.5,0.5)
logo.Rotation = 0

task.spawn(function()
    while logo.Parent do
        logo.Rotation = (logo.Rotation + RunService.RenderStepped:Wait()*180) % 360
    end
end)

-- TERMINAL TEXT AREA
local termText = Instance.new("TextLabel", frame)
termText.Size = UDim2.new(1,-40,0,130)
termText.Position = UDim2.new(0,20,0,60)
termText.BackgroundTransparency = 1
termText.Text = ""
termText.TextColor3 = Color3.fromRGB(0,255,0)
termText.Font = Enum.Font.Code
termText.TextSize = 14
termText.TextXAlignment = Enum.TextXAlignment.Left
termText.TextYAlignment = Enum.TextYAlignment.Top
termText.TextWrapped = true

-- LOADING BAR
local barBack = Instance.new("Frame", frame)
barBack.Size = UDim2.new(1,-40,0,6)
barBack.Position = UDim2.new(0,20,1,-60)
barBack.BackgroundColor3 = Color3.fromRGB(40,40,40)
Instance.new("UICorner", barBack).CornerRadius = UDim.new(0,3)

local bar = Instance.new("Frame", barBack)
bar.Size = UDim2.new(0,0,1,0)
bar.BackgroundColor3 = Color3.fromRGB(120,140,255)
Instance.new("UICorner", bar).CornerRadius = UDim.new(1,0)

-- PARTICLES INSIDE FRAME
local emit = Instance.new("ParticleEmitter", frame)
emit.Texture = "rbxassetid://243660364"
emit.Rate = 6
emit.Lifetime = NumberRange.new(3,4)
emit.Speed = NumberRange.new(.2,.5)
emit.Size = NumberSequence.new(.35)
emit.Transparency = NumberSequence.new(.7)
emit.LightInfluence = 0
emit.Color = ColorSequence.new(Color3.fromRGB(180,180,255))

-- SOUND
local function sound(id)
	local s = Instance.new("Sound", SoundService)
	s.SoundId = "rbxassetid://"..id
	s.Volume = .45
	s:Play()
	Debris:AddItem(s,2)
end
sound(9118828567)

-- ENTRANCE ANIMATION
local tweenInfo = TweenInfo.new(3, Enum.EasingStyle.Sine, Enum.EasingDirection.Out)
TweenService:Create(frame, tweenInfo, {Size = UDim2.new(0,400,0,300), BackgroundTransparency = 0.6}):Play()
TweenService:Create(stroke, tweenInfo, {Transparency = 0.25}):Play()
TweenService:Create(bar, TweenInfo.new(3), {Size = UDim2.new(1,0,1,0)}):Play()

-- TERMINAL-TYPING EFFECT
local messages = {
    "[SYSTEM] Welcome Back, "..LocalPlayer.Name..".",
    "[SYSTEM] Initializing AXIOS GUI...",
    "[SYSTEM] Loading modules...",
    "[SYSTEM] Applying neon effects...",
    "[SYSTEM] Setup complete!"
}
task.spawn(function()
    termText.Text = ""
    for _,msg in ipairs(messages) do
        for i=1,#msg do
            termText.Text = termText.Text..msg:sub(i,i)
            task.wait(0.03)
        end
        termText.Text = termText.Text.."\n"
        task.wait(0.3)
    end
end)

-- DRAGGING
local dragging, dragStart, startPos
local function startDrag(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = frame.Position
	end
end
local function updateDrag(input)
	if dragging then
		local delta = input.Position - dragStart
		frame.Position = startPos + UDim2.new(0, delta.X, 0, delta.Y)
	end
end
local function stopDrag(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end
frame.InputBegan:Connect(startDrag)
frame.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		updateDrag(input)
	end
end)
UIS.InputEnded:Connect(stopDrag)

-- AUTOMATIC NEON / RAINBOW
local hue = 0
RunService.RenderStepped:Connect(function(dt)
	hue = (hue + dt*0.15) % 1
	local c = Color3.fromHSV(hue, 1, 1)
	stroke.Color = c
	bar.BackgroundColor3 = c
	emit.Color = ColorSequence.new(c)
end)

-- TEXTBOX + BUTTON
local box = Instance.new("TextBox", frame)
box.Position = UDim2.new(0,20,0,200)
box.Size = UDim2.new(1,-40,0,40)
box.PlaceholderText = "Enter key"
box.Font = Enum.Font.Gotham
box.TextSize = 15
box.BackgroundColor3 = Color3.fromRGB(22,22,28)
box.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", box).CornerRadius = UDim.new(0,12)

local btn = Instance.new("TextButton", frame)
btn.Position = UDim2.new(0,20,0,250)
btn.Size = UDim2.new(1,-40,0,40)
btn.Text = "UNLOCK"
btn.Font = Enum.Font.GothamSemibold
btn.TextSize = 15
btn.BackgroundColor3 = Color3.fromRGB(55,55,75)
btn.TextColor3 = Color3.new(1,1,1)
Instance.new("UICorner", btn).CornerRadius = UDim.new(0,12)

-- KEY FUNCTION
local function k(x)
	local r = 0
	for i=1,#x do r = r + x:byte(i) end
	return r
end
local function submit()
	if k(box.Text)==150 then
		sound(9118823103)
		btn.Text = "VERIFYING..."
		task.wait(1)
		btn.Text = "SUCCESS"
		TweenService:Create(blur, TweenInfo.new(.3), {Size = 0}):Play()
		task.wait(.4)
		gui:Destroy()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/AAPVdev/scripts/refs/heads/main/UI_LimbExtender.lua"))()
	else
		sound(9118822684)
		btn.Text = "INVALID"
		task.wait(.8)
		btn.Text = "UNLOCK"
	end
end
btn.MouseButton1Click:Connect(submit)
UIS.InputBegan:Connect(function(i,g)
	if not g and i.KeyCode == Enum.KeyCode.Return then
		submit()
	end
end)

-- GLOWING CIRCLES WITH TRAILS INSIDE GUI
local function createCircle()
    local circle = Instance.new("Frame", frame)
    circle.Size = UDim2.new(0, 6, 0, 6)
    circle.Position = UDim2.new(math.random(),0, math.random(),0)
    circle.AnchorPoint = Vector2.new(0.5, 0.5)
    circle.BackgroundColor3 = Color3.fromRGB(180,180,255)
    circle.BorderSizePixel = 0
    Instance.new("UICorner", circle).CornerRadius = UDim.new(0.5, 0)

    -- Trail effect
    local trail = Instance.new("UIStroke", circle)
    trail.Color = circle.BackgroundColor3
    trail.Thickness = 1
    trail.Transparency = 0.5

    local dx = math.random(-50,50)/100
    local dy = math.random(-50,50)/100
    task.spawn(function()
        while circle.Parent do
            local pos = circle.Position
            local newX = math.clamp(pos.X.Scale + dx * 0.01, 0, 1)
            local newY = math.clamp(pos.Y.Scale + dy * 0.01, 0, 1)
            circle.Position = UDim2.new(newX,0,newY,0)
            task.wait(0.016)
        end
    end)
    task.spawn(function()
        while circle.Parent do
            if circle.Position.X.Scale >= 1 or circle.Position.X.Scale <= 0 then dx = -dx end
            if circle.Position.Y.Scale >= 1 or circle.Position.Y.Scale <= 0 then dy = -dy end
            task.wait(0.1)
        end
    end)
end

for i=1,15 do
    createCircle()
end
