local lp = game.Players.LocalPlayer
repeat wait() until lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")

local gui = Instance.new("ScreenGui", game.CoreGui)
gui.Name = "InterfaceFELIPE"

local click = Instance.new("Sound", gui)
click.SoundId = "rbxassetid://12221967"
click.Volume = 1

local abrir = Instance.new("TextButton", gui)
abrir.Size = UDim2.new(0, 120, 0, 40)
abrir.Position = UDim2.new(0, 10, 1, -50)
abrir.Text = "📂 Abrir Painel"
abrir.BackgroundColor3 = Color3.fromRGB(0, 170, 255)
abrir.TextColor3 = Color3.new(1, 1, 1)
abrir.Font = Enum.Font.GothamBold
abrir.TextSize = 18
abrir.Visible = false

local painel = Instance.new("Frame", gui)
painel.Size = UDim2.new(0, 300, 0, 420)
painel.Position = UDim2.new(0.5, -150, 0.5, -210)
painel.BackgroundColor3 = Color3.fromRGB(255, 140, 0)
painel.AnchorPoint = Vector2.new(0.5, 0.5)
painel.Active = true
painel.Draggable = true
painel.BackgroundTransparency = 1

-- Adicionar cantos arredondados
local corner = Instance.new("UICorner", painel)
corner.CornerRadius = UDim.new(0, 12)

game:GetService("TweenService"):Create(painel, TweenInfo.new(0.5), {
    BackgroundTransparency = 0
}):Play()

local fechar = Instance.new("TextButton", painel)
fechar.Size = UDim2.new(0, 30, 0, 30)
fechar.Position = UDim2.new(0, -15, 0, -15)
fechar.Text = "❌"
fechar.TextColor3 = Color3.fromRGB(255, 0, 0)
fechar.BackgroundTransparency = 1
fechar.Font = Enum.Font.GothamBold
fechar.TextSize = 24
fechar.MouseButton1Click:Connect(function()
    painel.Visible = false
    abrir.Visible = true
    click:Play()
end)

abrir.MouseButton1Click:Connect(function()
    painel.Visible = true
    abrir.Visible = false
    click:Play()
end)

-- Título do painel
local titulo = Instance.new("TextLabel", painel)
titulo.Size = UDim2.new(1, 0, 0, 40)
titulo.Position = UDim2.new(0, 0, 0, 0)
titulo.Text = "⚡ FELIPE HACKS"
titulo.BackgroundColor3 = Color3.fromRGB(200, 100, 0)
titulo.TextColor3 = Color3.new(1, 1, 1)
titulo.Font = Enum.Font.GothamBold
titulo.TextSize = 20
titulo.TextStrokeTransparency = 0.5

local cornerTitulo = Instance.new("UICorner", titulo)
cornerTitulo.CornerRadius = UDim.new(0, 12)

local aba = Instance.new("TextButton", painel)
aba.Size = UDim2.new(0, 280, 0, 30)
aba.Position = UDim2.new(0, 10, 0, 50)
aba.Text = "⚡ Poderes"
aba.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
aba.TextColor3 = Color3.new(1, 1, 1)
aba.Font = Enum.Font.GothamBold
aba.TextSize = 16

local cornerAba = Instance.new("UICorner", aba)
cornerAba.CornerRadius = UDim.new(0, 8)

local frame = Instance.new("ScrollingFrame", painel)
frame.Size = UDim2.new(1, -20, 1, -80)
frame.Position = UDim2.new(0, 10, 0, 90)
frame.BackgroundTransparency = 1
frame.Visible = true
frame.CanvasSize = UDim2.new(0, 0, 0, 600) -- Para rolar se tiver muitos botões
frame.ScrollBarThickness = 6

aba.MouseButton1Click:Connect(function()
    frame.Visible = true
    click:Play()
end)

-- Variáveis globais para controle de estado
local estados = {
    velocidade = false,
    plataforma = false,
    visao = false,
    noclip = false,
    fly = false,
    godmode = false,
    infinitojump = false
}

local conexoes = {}

local function criarBotao(txt, cor, ordem, func, toggle)
    local b = Instance.new("TextButton", frame)
    b.Size = UDim2.new(1, -20, 0, 40)
    b.Position = UDim2.new(0, 10, 0, 10 + (ordem - 1) * 50)
    b.Text = txt
    b.BackgroundColor3 = cor
    b.TextColor3 = Color3.new(0, 0, 0)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 16
    b.AutoButtonColor = true
    
    local cornerBtn = Instance.new("UICorner", b)
    cornerBtn.CornerRadius = UDim.new(0, 8)
    
    b.MouseButton1Click:Connect(function()
        if toggle then
            -- Atualizar texto do botão para mostrar estado
            local estadoAtual = func()
            if estadoAtual then
                b.Text = txt .. " ✅"
                b.BackgroundColor3 = Color3.fromRGB(100, 255, 100)
            else
                b.Text = txt .. " ❌"
                b.BackgroundColor3 = cor
            end
        else
            func()
        end
        click:Play()
    end)
end

-- 🏃‍♂️ Velocidade (Toggle)
criarBotao("🏃‍♂️ Velocidade 250", Color3.fromRGB(255,255,0), 1, function()
    estados.velocidade = not estados.velocidade
    if estados.velocidade then
        lp.Character.Humanoid.WalkSpeed = 250
    else
        lp.Character.Humanoid.WalkSpeed = 16
    end
    return estados.velocidade
end, true)

-- 🧱 Plataforma Inteligente (Toggle)
local plataforma, con = nil, nil
criarBotao("🧱 Plataforma Inteligente", Color3.fromRGB(0,255,255), 2, function()
    estados.plataforma = not estados.plataforma
    
    if estados.plataforma then
        plataforma = Instance.new("Part", workspace)
        plataforma.Size = Vector3.new(8, 1, 8)
        plataforma.Anchored = true
        plataforma.CanCollide = true
        plataforma.Material = Enum.Material.Neon
        plataforma.Color = Color3.fromRGB(0, 255, 255)
        plataforma.Name = "PlataformaFELIPE"
        
        local altura = lp.Character.HumanoidRootPart.Position.Y - 4
        con = game:GetService("RunService").Heartbeat:Connect(function()
            if plataforma and lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
                local pos = lp.Character.HumanoidRootPart.Position
                if pos.Y > altura + 5 then 
                    altura = pos.Y - 4 
                end
                plataforma.Position = Vector3.new(pos.X, altura, pos.Z)
            end
        end)
    else
        if con then 
            con:Disconnect() 
            con = nil
        end
        if plataforma then 
            plataforma:Destroy() 
            plataforma = nil
        end
    end
    return estados.plataforma
end, true)

-- 👁️ Visão de Jogadores (Toggle)
criarBotao("👁️ Visão de Jogadores", Color3.fromRGB(100,255,100), 3, function()
    estados.visao = not estados.visao
    
    for _, p in pairs(game.Players:GetPlayers()) do
        if p ~= lp and p.Character then
            if estados.visao then
                -- Ativar ESP
                for _, part in pairs(p.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.Transparency = 0.3
                        part.Material = Enum.Material.Neon
                        part.Color = Color3.fromRGB(255, 50, 50)
                    end
                end
                
                if not p.Character:FindFirstChild("NomeFlutuante") then
                    local tag = Instance.new("BillboardGui", p.Character)
                    tag.Name = "NomeFlutuante"
                    tag.Size = UDim2.new(0, 200, 0, 50)
                    tag.Adornee = p.Character:FindFirstChild("Head") or p.Character:FindFirstChild("HumanoidRootPart")
                    tag.AlwaysOnTop = true
                    tag.MaxDistance = 500
                    
                    local texto = Instance.new("TextLabel", tag)
                    texto.Size = UDim2.new(1, 0, 1, 0)
                    texto.BackgroundTransparency = 1
                    texto.Text = p.Name
                    texto.TextColor3 = Color3.new(1, 0, 0)
                    texto.Font = Enum.Font.GothamBold
                    texto.TextSize = 14
                    texto.TextStrokeTransparency = 0.5
                end
            else
                -- Desativar ESP
                for _, part in pairs(p.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.Transparency = 0
                        part.Material = Enum.Material.Plastic
                        part.Color = Color3.fromRGB(255, 255, 255)
                    end
                end
                
                local tag = p.Character:FindFirstChild("NomeFlutuante")
                if tag then
                    tag:Destroy()
                end
            end
        end
    end
    return estados.visao
end, true)

-- 🚫 Noclip (Toggle)
criarBotao("🚫 Noclip", Color3.fromRGB(255,100,255), 4, function()
    estados.noclip = not estados.noclip
    
    if estados.noclip then
        if conexoes.noclip then conexoes.noclip:Disconnect() end
        
        conexoes.noclip = game:GetService("RunService").Stepped:Connect(function()
            if lp.Character then
                for _, part in pairs(lp.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end
        end)
    else
        if conexoes.noclip then 
            conexoes.noclip:Disconnect() 
            conexoes.noclip = nil
        end
        -- Restaurar colisão
        if lp.Character then
            for _, part in pairs(lp.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = true
                end
            end
        end
    end
    return estados.noclip
end, true)

-- 🦅 Fly (Toggle)
local flyBodyVelocity, flyBodyGyro = nil, nil
criarBotao("🦅 Voar", Color3.fromRGB(100,200,255), 5, function()
    estados.fly = not estados.fly
    
    if estados.fly then
        local char = lp.Character
        local root = char:FindFirstChild("HumanoidRootPart")
        
        if root then
            flyBodyVelocity = Instance.new("BodyVelocity")
            flyBodyVelocity.Parent = root
            flyBodyVelocity.MaxForce = Vector3.new(40000, 40000, 40000)
            
            flyBodyGyro = Instance.new("BodyGyro")
            flyBodyGyro.Parent = root
            flyBodyGyro.MaxTorque = Vector3.new(40000, 40000, 40000)
            
            -- Controles de voo
            conexoes.fly = game:GetService("RunService").Heartbeat:Connect(function()
                if char and root then
                    local camera = workspace.CurrentCamera
                    flyBodyGyro.CFrame = camera.CFrame
                    
                    local velocity = Vector3.new()
                    if UserInputService:IsKeyDown(Enum.KeyCode.W) then
                        velocity = velocity + (camera.CFrame.LookVector * 50)
                    end
                    if UserInputService:IsKeyDown(Enum.KeyCode.S) then
                        velocity = velocity + (camera.CFrame.LookVector * -50)
                    end
                    if UserInputService:IsKeyDown(Enum.KeyCode.A) then
                        velocity = velocity + (camera.CFrame.RightVector * -50)
                    end
                    if UserInputService:IsKeyDown(Enum.KeyCode.D) then
                        velocity = velocity + (camera.CFrame.RightVector * 50)
                    end
                    if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
                        velocity = velocity + Vector3.new(0, 50, 0)
                    end
                    if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
                        velocity = velocity + Vector3.new(0, -50, 0)
                    end
                    
                    flyBodyVelocity.Velocity = velocity
                end
            end)
        end
    else
        if conexoes.fly then 
            conexoes.fly:Disconnect() 
            conexoes.fly = nil
        end
        if flyBodyVelocity then 
            flyBodyVelocity:Destroy() 
            flyBodyVelocity = nil
        end
        if flyBodyGyro then 
            flyBodyGyro:Destroy() 
            flyBodyGyro = nil
        end
    end
    return estados.fly
end, true)

-- 💪 God Mode (Toggle)
criarBotao("💪 God Mode", Color3.fromRGB(255,50,50), 6, function()
    estados.godmode = not estados.godmode
    
    if estados.godmode then
        local char = lp.Character
        local humanoid = char:FindFirstChild("Humanoid")
        
        if humanoid then
            humanoid.MaxHealth = math.huge
            humanoid.Health = math.huge
        end
    else
        local char = lp.Character
        local humanoid = char:FindFirstChild("Humanoid")
        
        if humanoid then
            humanoid.MaxHealth = 100
            humanoid.Health = 100
        end
    end
    return estados.godmode
end, true)

-- 🦘 Infinite Jump (Toggle)
criarBotao("🦘 Pulo Infinito", Color3.fromRGB(255,200,100), 7, function()
    estados.infinitojump = not estados.infinitojump
    
    if estados.infinitojump then
        conexoes.jump = UserInputService.JumpRequest:Connect(function()
            if lp.Character and lp.Character:FindFirstChild("Humanoid") then
                lp.Character.Humanoid:ChangeState("Jumping")
            end
        end)
    else
        if conexoes.jump then 
            conexoes.jump:Disconnect() 
            conexoes.jump = nil
        end
    end
    return estados.infinitojump
end, true)

-- 🎯 Teleport para Spawn
criarBotao("🎯 Teleport Spawn", Color3.fromRGB(150,255,150), 8, function()
    local spawnPoint = workspace:FindFirstChild("SpawnPoint") or workspace:FindFirstChildOfClass("SpawnLocation")
    if spawnPoint then
        lp.Character.HumanoidRootPart.CFrame = spawnPoint.CFrame + Vector3.new(0, 5, 0)
    else
        -- Tentar encontrar área segura
        lp.Character.HumanoidRootPart.CFrame = CFrame.new(0, 50, 0)
    end
end, false)

-- 🔧 Reset Personagem
criarBotao("🔧 Reset Personagem", Color3.fromRGB(200,200,200), 9, function()
    lp.Character:BreakJoints()
end, false)

-- Limpeza quando o script for removido
gui.Destroying:Connect(function()
    for _, conexao in pairs(conexoes) do
        if conexao then
            conexao:Disconnect()
        end
    end
    if plataforma then
        plataforma:Destroy()
    end
end)

-- Mostrar botão de abrir após carregar
wait(1)
abrir.Visible = true

print("🎮 Interface FELIPE HACKS carregada com sucesso!")
