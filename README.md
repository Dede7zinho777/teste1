-- ===========================================
-- MENU PARA TESTAR ANTI-CHEAT (VERSÃO EXECUTOR)
-- ===========================================

-- CARREGAR A BIBLIOTECA (UI)
local library = loadstring(game:HttpGet("https://raw.githubusercontent.com/preztel/AzureLibrary/master/uilib.lua", true))()

-- CRIAR JANELA PRINCIPAL
local Menu = library:CreateWindow('TESTE ANTI-CHEAT', {
    topcolor = Color3.fromRGB(30, 30, 30),
    underlinecolor = Color3.fromRGB(0, 255, 140),
    bgcolor = Color3.fromRGB(35, 35, 35)
})

-- ===========================================
-- SEÇÃO 1: TESTES BÁSICOS
-- ===========================================
Menu:Section('⚡ TESTES RÁPIDOS')

-- BOTÃO: VIDA INFINITA (teste rápido)
Menu:Button('VIDA INFINITA (1 segundo)', function()
    local player = game:GetService("Players").LocalPlayer
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.Health = 100
        print("✅ Vida regenerada!")
    end
end)

-- BOTÃO: VELOCIDADE (teste rápido)
Menu:Button('AUMENTAR VELOCIDADE', function()
    local player = game:GetService("Players").LocalPlayer
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = 50
        print("✅ Velocidade = 50")
    end
end)

-- BOTÃO: RESETAR VELOCIDADE
Menu:Button('RESETAR VELOCIDADE', function()
    local player = game:GetService("Players").LocalPlayer
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = 16
        print("✅ Velocidade = 16 (normal)")
    end
end)

-- ===========================================
-- SEÇÃO 2: CONTROLES LIGA/DESLIGA
-- ===========================================
Menu:Section('🎮 CONTROLES CONTÍNUOS')

-- VARIÁVEIS PARA CONTROLE
local status = {
    voando = false,
    velocidadeAlta = false,
    invisivel = false
}

-- TOGGLE: VOAR
Menu:Toggle('MODO VOAR', 
    {flag = "voar", default = false},
    function(valor)
        status.voando = valor
        local player = game:GetService("Players").LocalPlayer
        
        if valor then
            -- ATIVAR VOO
            print("🦅 Voo ATIVADO")
            
            -- Cria um loop para voar
            spawn(function()
                while status.voando do
                    wait(0.1)
                    if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                        -- Voa na direção que o jogador olha
                        local camera = workspace.CurrentCamera
                        local direction = camera.CFrame.LookVector * 50
                        player.Character.HumanoidRootPart.Velocity = Vector3.new(direction.X, 10, direction.Z)
                    end
                end
            end)
        else
            -- DESATIVAR VOO
            print("🦅 Voo DESATIVADO")
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                player.Character.HumanoidRootPart.Velocity = Vector3.new(0,0,0)
            end
        end
    end
)

-- TOGGLE: VELOCIDADE ALTA
Menu:Toggle('VELOCIDADE ALTA', 
    {flag = "speed", default = false},
    function(valor)
        status.velocidadeAlta = valor
        local player = game:GetService("Players").LocalPlayer
        
        if valor then
            print("⚡ Velocidade alta ATIVADA")
            spawn(function()
                while status.velocidadeAlta do
                    wait(0.1)
                    if player.Character and player.Character:FindFirstChild("Humanoid") then
                        player.Character.Humanoid.WalkSpeed = 100
                    end
                end
            end)
        else
            print("⚡ Velocidade alta DESATIVADA")
            if player.Character and player.Character:FindFirstChild("Humanoid") then
                player.Character.Humanoid.WalkSpeed = 16
            end
        end
    end
)

-- ===========================================
-- SEÇÃO 3: CONTROLES DESLIZANTES
-- ===========================================
Menu:Section('🎚️ AJUSTES FINOS')

-- SLIDER: VELOCIDADE VARIÁVEL
Menu:Slider('VELOCIDADE PERSONALIZADA', 
    {
        flag = "speed_custom",
        min = 16,
        max = 200,
        default = 16
    },
    function(valor)
        local player = game:GetService("Players").LocalPlayer
        if player.Character and player.Character:FindFirstChild("Humanoid") then
            player.Character.Humanoid.WalkSpeed = valor
            print("🎚️ Velocidade: " .. valor)
        end
    end
)

-- SLIDER: PULO ALTO
Menu:Slider('ALTURA DO PULO', 
    {
        flag = "jump_power",
        min = 50,
        max = 200,
        default = 50
    },
    function(valor)
        local player = game:GetService("Players").LocalPlayer
        if player.Character and player.Character:FindFirstChild("Humanoid") then
            player.Character.Humanoid.JumpPower = valor
            print("🎚️ Pulo: " .. valor)
        end
    end
)

-- ===========================================
-- SEÇÃO 4: LISTA DE OPÇÕES
-- ===========================================
Menu:Section('📋 TIPOS DE TESTE')

-- DROPDOWN: ESCOLHER TESTE
Menu:Dropdown('O QUE TESTAR?',
    {
        flag = "tipo_teste",
        list = {"Anti-Speed", "Anti-Fly", "Anti-TP", "Anti-ESP"}
    },
    function(valor)
        print("🔍 Testando: " .. valor)
        
        if valor == "Anti-Speed" then
            print("👉 Mude a velocidade para ver se o anti-cheat volta ao normal")
        elseif valor == "Anti-Fly" then
            print("👉 Ative o modo voar para ver se o anti-cheat derruba")
        elseif valor == "Anti-TP" then
            print("👉 Use teletransporte para testar")
        elseif valor == "Anti-ESP" then
            print("👉 Teste se detecta wallhack")
        end
    end
)

-- ===========================================
-- SEÇÃO 5: TECLAS DE ATALHO
-- ===========================================
Menu:Section('⌨️ ATALHOS')

-- BIND: TECLA PARA ATIVAR TUDO
Menu:Bind('ATALHO PARA TESTAR',
    {
        flag = "teste_key",
        default = Enum.KeyCode.F,  -- TECLA F
        kbonly = false
    },
    function(input, pressionado)
        if pressionado then
            print("🎯 TESTE RÁPIDO ATIVADO!")
            
            -- Faz vários testes ao mesmo tempo
            local player = game:GetService("Players").LocalPlayer
            if player.Character then
                if player.Character:FindFirstChild("Humanoid") then
                    player.Character.Humanoid.WalkSpeed = 200
                    player.Character.Humanoid.JumpPower = 150
                    wait(2)
                    player.Character.Humanoid.WalkSpeed = 16
                    player.Character.Humanoid.JumpPower = 50
                end
            end
        end
    end
)

-- ===========================================
-- AVISO NA TELA
-- ===========================================
wait(1)
game:GetService("StarterGui"):SetCore("SendNotification", {
    Title = "✅ Menu Carregado!",
    Text = "Olhe no canto superior esquerdo",
    Duration = 3
})

print("🎮 Menu pronto para uso! Olhe no canto superior esquerdo do jogo")
