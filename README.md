local WindUI = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()

-- 🎨 1. TEMA TOTAL PURPLE (ROXO NEON SÓLIDO)
WindUI:AddTheme({
    Name = "TotalPurple",
    Accent = Color3.fromHex("#A020F0"), -- Roxo Neon Principal
    
    -- Fundo e Janela em variações sólidas de Roxo
    Background = Color3.fromHex("#1A0033"),       -- Fundo Externo
    WindowBackground = Color3.fromHex("#2D0059"), -- Janela (Roxo Sólido)
    ElementBackground = Color3.fromHex("#3D007A"),-- Botões (Roxo de Destaque)
    
    Text = Color3.fromHex("#FFFFFF"), 
    Outline = Color3.fromHex("#A020F0"), -- Borda Roxo Neon
    Icon = Color3.fromHex("#FFFFFF")
})
WindUI:SetTheme("TotalPurple")

-- 🪟 2. JANELA SÓLIDA (SEM TRANSPARÊNCIA E SEM IMAGEM)
local Window = WindUI:CreateWindow({
    Title = "GAMBIARRA HUB ⚡",
    Icon = "lucide:zap",
    Author = "By Arthur",
    Folder = "GambiarraSolidPurple",
    Size = UDim2.fromOffset(580, 460),
    Transparent = false, -- Garante que o fundo roxo fique sólido
})

-- ✨ 3. BOTÃO DE ABRIR (ROXO NEON PURO)
Window:EditOpenButton({
    Title = "⚡ Gambiarra",
    Icon = "lucide:zap",
    CornerRadius = UDim.new(0, 25),
    StrokeThickness = 2,
    Color = ColorSequence.new(Color3.fromHex("#A020F0")), -- Roxo Neon Sem Degradê
    Draggable = true,
})

-- 📂 4. ABAS E FUNÇÕES (ESTRUTURA FINAL)
local BloxTab = Window:Tab({ Title = "Blox Fruits", Icon = "lucide:anchor" })
local PlayerTab = Window:Tab({ Title = "Personagem", Icon = "lucide:user" })

-- ⚔️ SEÇÃO BLOX FRUITS (SCRIPT ULTIMATE HUB)
local BloxSec = BloxTab:Section({ Title = "🔥 Ultimate Functions", Opened = true })

BloxSec:Button({
    Title = "🚀 EXECUTAR ULTIMATE HUB",
    Callback = function()
        -- Script completo que você pediu anteriormente
        loadstring(game:HttpGet("https://raw.githubusercontent.com/UltimateHub/BloxFruits/main/script.lua"))()
    end
})

-- 🧍 SEÇÃO PERSONAGEM (CONTROLES SÓLIDOS)
local PlayerSec = PlayerTab:Section({ Title = "Movimentação", Opened = true })
local state = { ws = 16, god = false }

PlayerSec:Slider({
    Title = "Velocidade",
    Value = {Min = 16, Max = 300, Default = 16},
    Callback = function(v) state.ws = v end
})

PlayerSec:Toggle({
    Title = "Vida Infinita (God)",
    Callback = function(v) state.god = v end
})

-- 🧠 5. LÓGICA DE EXECUÇÃO
game:GetService("RunService").Stepped:Connect(function()
    pcall(function()
        local char = game.Players.LocalPlayer.Character
        if char and char:FindFirstChild("Humanoid") then
            char.Humanoid.WalkSpeed = state.ws
            if state.god then char.Humanoid.Health = 100 end
        end
    end)
end)

BloxTab:Select()

WindUI:Notify({
    Title = "GAMBIARRA HUB",
    Content = "Modo Total Roxo Neon Ativado! 👊💜",
    Duration = 5,
    Icon = "lucide:check-circle"
})

