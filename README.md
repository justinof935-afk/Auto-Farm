--// GUI
local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local Toggle = Instance.new("TextButton")

ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

Frame.Parent = ScreenGui
Frame.Size = UDim2.new(0, 180, 0, 100)
Frame.Position = UDim2.new(0.05, 0, 0.25, 0)
Frame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
Frame.BorderSizePixel = 0
Frame.Active = true
Frame.Draggable = true
Frame.BackgroundTransparency = 0.1

Title.Parent = Frame
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundTransparency = 1
Title.Text = "auto farm - by drake"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextScaled = true
Title.Font = Enum.Font.GothamBold

Toggle.Parent = Frame
Toggle.Size = UDim2.new(1, -20, 0, 40)
Toggle.Position = UDim2.new(0, 10, 0, 50)
Toggle.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
Toggle.Text = "OFF"
Toggle.TextColor3 = Color3.fromRGB(255, 255, 255)
Toggle.Font = Enum.Font.GothamBold
Toggle.TextScaled = true
Toggle.BorderSizePixel = 0

--// Script de Auto Farm
local on = false
local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local humroot = char:WaitForChild("HumanoidRootPart")

local farmFolder = workspace:WaitForChild("FarmIlegal"):WaitForChild("Essencia")

Toggle.MouseButton1Click:Connect(function()
    on = not on
    
    if on then
        Toggle.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        Toggle.Text = "ON"
    else
        Toggle.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        Toggle.Text = "OFF"
    end
end)

task.spawn(function()
    while true do
        task.wait(2)

        if on then
            -- pega todas as parts dentro da pasta
            local parts = farmFolder:GetChildren()
            if #parts == 0 then continue end
            
            -- escolhe aleatória
            local chosen = parts[math.random(1, #parts)]

            -- teleporta
            if chosen:IsA("BasePart") then
                humroot.CFrame = chosen.CFrame + Vector3.new(0, 5, 0)
            end

            -- acha ProximityPrompt dentro da Part
            local prompt = chosen:FindFirstChildWhichIsA("ProximityPrompt", true)

            if prompt then
                -- Ajusta prompt
                prompt.HoldDuration = 0
                prompt.MaxActivationDistance = 9999

                -- Pressiona automaticamente
                pcall(function()
                    fireproximityprompt(prompt)
                end)
            end
        end
    end
end)
