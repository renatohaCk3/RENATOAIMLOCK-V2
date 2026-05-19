loadstring([[
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local aimlockEnabled = false
local currentTarget = nil

-- ==================== GUI PEQUENA ====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = player:WaitForChild("PlayerGui")

local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 110, 0, 45)
Frame.Position = UDim2.new(0, 20, 0, 20)
Frame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
Frame.BorderSizePixel = 0
Frame.BackgroundTransparency = 0.3
Frame.Parent = ScreenGui

Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 8)

local TextLabel = Instance.new("TextLabel")
TextLabel.Size = UDim2.new(1, 0, 1, 0)
TextLabel.BackgroundTransparency = 1
TextLabel.Text = "[V]-Lock"
TextLabel.TextColor3 = Color3.fromRGB(255, 60, 60)
TextLabel.TextScaled = true
TextLabel.Font = Enum.Font.GothamBold
TextLabel.Parent = Frame

-- ==================== PEGAR ALVO ====================
local function getClosestPlayer()
    local closest, shortest = nil, math.huge
    local myRoot = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if not myRoot then return nil end

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= player and plr.Character then
            local root = plr.Character:FindFirstChild("HumanoidRootPart")
            local hum = plr.Character:FindFirstChild("Humanoid")
            if root and hum and hum.Health > 0 then
                local dist = (root.Position - myRoot.Position).Magnitude
                if dist < shortest and dist < 500 then
                    shortest = dist
                    closest = plr
                end
            end
        end
    end
    return closest
end

-- ==================== LOOP PRINCIPAL ====================
RunService.RenderStepped:Connect(function()
    if not aimlockEnabled then
        TextLabel.Text = "[V]-Lock"
        TextLabel.TextColor3 = Color3.fromRGB(255, 60, 60)
        currentTarget = nil
        return
    end

    -- Verifica se o alvo morreu
    if currentTarget then
        local character = currentTarget.Character
        local humanoid = character and character:FindFirstChild("Humanoid")
        
        if not character or not character:FindFirstChild("Head") or (humanoid and humanoid.Health <= 0) then
            currentTarget = nil
            aimlockEnabled = false   -- Desativa automaticamente quando o alvo morre
        end
    end

    -- Se não tem alvo, não faz nada
    if not currentTarget then
        TextLabel.Text = "[V]-Lock"
        TextLabel.TextColor3 = Color3.fromRGB(255, 60, 60)
        return
    end

    -- Aimlock no alvo
    if currentTarget and currentTarget.Character and currentTarget.Character:FindFirstChild("Head") and player.Character then
        local root = player.Character:FindFirstChild("HumanoidRootPart")
        local head = player.Character:FindFirstChild("Head")
        local targetHead = currentTarget.Character.Head

        if root and head then
            local targetPos = targetHead.Position
            local lookCFrame = CFrame.lookAt(root.Position, targetPos)

            root.CFrame = root.CFrame:Lerp(lookCFrame, 0.27)

            if head:FindFirstChild("Neck") then
                local neck = head.Neck
                local dir = (targetPos - head.Position).Unit
                neck.C0 = neck.C0:Lerp(CFrame.new(neck.C0.Position) * CFrame.lookAt(Vector3.new(), head.CFrame:VectorToObjectSpace(dir)), 0.38)
            end
        end

        TextLabel.Text = "[V]-Lock"
        TextLabel.TextColor3 = Color3.fromRGB(0, 255, 100)
    end
end)

-- ==================== TOGGLE V ====================
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.V then
        aimlockEnabled = not aimlockEnabled
        if aimlockEnabled then
            currentTarget = getClosestPlayer()
        else
            currentTarget = nil
        end
    end
end)

print("✅ [V]-Lock carregado! (Para quando o alvo morre)")
]])()
