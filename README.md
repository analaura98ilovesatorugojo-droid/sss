-- Coloque este script em StarterGui > ScreenGui > LocalScript

local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera

-- Função para garantir que o personagem está carregado
local function getCharacter()
    return player.Character or player.CharacterAdded:Wait()
end

-- GUI
local screenGui = Instance.new("ScreenGui", player.PlayerGui)
local frame = Instance.new("Frame", screenGui)
frame.Size = UDim2.new(0, 200, 0, 100)
frame.Position = UDim2.new(0, 10, 0, 10)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
frame.BackgroundTransparency = 0.3

local label = Instance.new("TextLabel", frame)
label.Size = UDim2.new(1,0,0.5,0)
label.Position = UDim2.new(0,0,0,0)
label.Text = "Wallhop Script"
label.TextColor3 = Color3.new(1,1,1)
label.BackgroundTransparency = 1

local toggle = Instance.new("TextButton", frame)
toggle.Size = UDim2.new(1,0,0.5,0)
toggle.Position = UDim2.new(0,0,0.5,0)
toggle.Text = "Ativar"
toggle.BackgroundColor3 = Color3.fromRGB(50,150,50)
toggle.TextColor3 = Color3.new(1,1,1)

local ativo = false

toggle.MouseButton1Click:Connect(function()
    ativo = not ativo
    toggle.Text = ativo and "Desativar" or "Ativar"
    toggle.BackgroundColor3 = ativo and Color3.fromRGB(200,50,50) or Color3.fromRGB(50,150,50)
end)

-- Função para girar a câmera ao pular
local function onJump()
    if not ativo then return end
    local currentCFrame = camera.CFrame
    local rotation = CFrame.Angles(0, math.rad(45), 0)
    camera.CFrame = currentCFrame * rotation
end

-- Conectar ao evento de pulo
local function connectJump()
    local character = getCharacter()
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.StateChanged:Connect(function(_, new)
            if new == Enum.HumanoidStateType.Jumping then
                onJump()
            end
        end)
    end
end

-- Reconectar sempre que o personagem for recarregado
player.CharacterAdded:Connect(connectJump)
connectJump()


Dicas para testar:
Certifique-se de que o script está em um LocalScript dentro de um ScreenGui em StarterGui.
Clique em "Ativar" na interface.
Pule com o personagem e a câmera deve girar 45 graus a cada pulo.


Se ainda não funcionar, me envie a mensagem de erro ou descreva o que acontece para que eu possa te ajudar a corrigir!






vira 45 graus, dps volta



PensandoBrain
Aqui está o script ajustado para girar a câmera 45 graus ao pular e, após um curto tempo (por exemplo, 0,3 segundos), voltar para a posição original:



-- Coloque este script em StarterGui > ScreenGui > LocalScript

local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera

-- Função para garantir que o personagem está carregado
local function getCharacter()
    return player.Character or player.CharacterAdded:Wait()
end

-- GUI
local screenGui = Instance.new("ScreenGui", player.PlayerGui)
local frame = Instance.new("Frame", screenGui)
frame.Size = UDim2.new(0, 200, 0, 100)
frame.Position = UDim2.new(0, 10, 0, 10)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
frame.BackgroundTransparency = 0.3

local label = Instance.new("TextLabel", frame)
label.Size = UDim2.new(1,0,0.5,0)
label.Position = UDim2.new(0,0,0,0)
label.Text = "Wallhop Script"
label.TextColor3 = Color3.new(1,1,1)
label.BackgroundTransparency = 1

local toggle = Instance.new("TextButton", frame)
toggle.Size = UDim2.new(1,0,0.5,0)
toggle.Position = UDim2.new(0,0,0.5,0)
toggle.Text = "Ativar"
toggle.BackgroundColor3 = Color3.fromRGB(50,150,50)
toggle.TextColor3 = Color3.new(1,1,1)

local ativo = false

toggle.MouseButton1Click:Connect(function()
    ativo = not ativo
    toggle.Text = ativo and "Desativar" or "Ativar"
    toggle.BackgroundColor3 = ativo and Color3.fromRGB(200,50,50) or Color3.fromRGB(50,150,50)
end)

-- Função para girar a câmera ao pular e depois voltar
local function onJump()
    if not ativo then return end
    local originalCFrame = camera.CFrame
    local rotation = CFrame.Angles(0, math.rad(45), 0)
    camera.CFrame = originalCFrame * rotation
    -- Espera 0.3 segundos e volta para a posição original
    task.wait(0.3)
    camera.CFrame = originalCFrame
end

-- Conectar ao evento de pulo
local function connectJump()
    local character = getCharacter()
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if humanoid then
        humanoid.StateChanged:Connect(function(_, new)
            if new == Enum.HumanoidStateType.Jumping then
                onJump()
            end
        end)
    end
end

-- Reconectar sempre que o personagem for recarregado
player.CharacterAdded:Connect(connectJump)
connectJump()
