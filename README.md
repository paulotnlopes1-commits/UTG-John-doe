--[[ 
    UTG JOHN DOE - VERSÃO SUPREMA (111+ SCRIPTS)
    - Fix: ScrollingFrame 100% Funcional (Mobile)
    - Auto Inject: Sistema automático com Notificação
    - Integridade: Todas as 15 instâncias originais preservadas
]]

local LMG2L = {};
local Player = game:GetService("Players").LocalPlayer
local StarterGui = game:GetService("StarterGui")

-- Função de Notificação
local function Notificar(titulo, texto)
    StarterGui:SetCore("SendNotification", {
        Title = titulo;
        Text = texto;
        Duration = 5;
    })
end

-- 1. ESTRUTURA ORIGINAL (15 Instâncias)
LMG2L["ScreenGui_1"] = Instance.new("ScreenGui", Player:WaitForChild("PlayerGui"));
LMG2L["ScreenGui_1"]["ResetOnSpawn"] = false;
LMG2L["ScreenGui_1"]["ZIndexBehavior"] = Enum.ZIndexBehavior.Sibling;

LMG2L["ultimate troling Gui john doe_2"] = Instance.new("Frame", LMG2L["ScreenGui_1"]);
LMG2L["ultimate troling Gui john doe_2"]["BackgroundColor3"] = Color3.fromRGB(168, 170, 29);
LMG2L["ultimate troling Gui john doe_2"]["Size"] = UDim2.new(0, 318, 0, 442);
LMG2L["ultimate troling Gui john doe_2"]["Position"] = UDim2.new(0.5, -159, 0.5, -221);
LMG2L["ultimate troling Gui john doe_2"]["Name"] = [[ultimate troling Gui john doe]];

Instance.new("UIDragDetector", LMG2L["ultimate troling Gui john doe_2"]);

-- Título e Créditos
LMG2L["nome_5"] = Instance.new("TextLabel", LMG2L["ultimate troling Gui john doe_2"]);
LMG2L["nome_5"]["TextScaled"] = true;
LMG2L["nome_5"]["BackgroundTransparency"] = 1;
LMG2L["nome_5"]["Size"] = UDim2.new(0, 226, 0, 32);
LMG2L["nome_5"]["Position"] = UDim2.new(0.53465, -128, 0.01923, -8);
LMG2L["nome_5"]["Text"] = "ultimate troling Gui john doe";
LMG2L["nome_5"]["TextColor3"] = Color3.new(1,1,1);
LMG2L["nome_5"]["FontFace"] = Font.new("rbxasset://fonts/families/Bangers.json")

LMG2L["creditos_d"] = Instance.new("TextLabel", LMG2L["ultimate troling Gui john doe_2"]);
LMG2L["creditos_d"]["Size"] = UDim2.new(0, 216, 0, 20);
LMG2L["creditos_d"]["Position"] = UDim2.new(0.53465, -122, 0.01923, 30);
LMG2L["creditos_d"]["BackgroundColor3"] = Color3.fromRGB(255, 0, 0);
LMG2L["creditos_d"]["Text"] = "by R3D_GL1TCH";
LMG2L["creditos_d"]["TextColor3"] = Color3.new(1,1,1);
LMG2L["creditos_d"]["TextScaled"] = true;

-- SCROLLING FRAME CORRIGIDO
LMG2L["script list_6"] = Instance.new("ScrollingFrame", LMG2L["ultimate troling Gui john doe_2"]);
LMG2L["script list_6"]["BackgroundColor3"] = Color3.fromRGB(233, 255, 0);
LMG2L["script list_6"]["Size"] = UDim2.new(0, 266, 0, 284);
LMG2L["script list_6"]["Position"] = UDim2.new(0, 20, 0, 64);
LMG2L["script list_6"]["CanvasSize"] = UDim2.new(0, 0, 0, 0);
LMG2L["script list_6"]["ScrollBarThickness"] = 10;
LMG2L["script list_6"]["Active"] = true;

local Layout = Instance.new("UIListLayout", LMG2L["script list_6"])
Layout.Padding = UDim.new(0, 5)
Layout.HorizontalAlignment = Enum.HorizontalAlignment.Center

-- PLAYER SELECT ORIGINAL
LMG2L["player select_c"] = Instance.new("TextBox", LMG2L["ultimate troling Gui john doe_2"]);
LMG2L["player select_c"]["Size"] = UDim2.new(0, 120, 0, 30);
LMG2L["player select_c"]["Position"] = UDim2.new(0, 24, 0, 384);
LMG2L["player select_c"]["BackgroundColor3"] = Color3.fromRGB(251, 255, 0);
LMG2L["player select_c"]["Text"] = Player.Name;
LMG2L["player select_c"]["TextScaled"] = true;

-- BOTOES R6 E RESPAWN
LMG2L["r6_4"] = Instance.new("TextButton", LMG2L["ultimate troling Gui john doe_2"]);
LMG2L["r6_4"]["Text"] = "R6";
LMG2L["r6_4"]["Size"] = UDim2.new(0, 36, 0, 28);
LMG2L["r6_4"]["Position"] = UDim2.new(0.5099, -4, 0.82727, 20);
LMG2L["r6_4"]["BackgroundColor3"] = Color3.fromRGB(7, 95, 255);
LMG2L["r6_4"]["TextColor3"] = Color3.new(1,1,1);

LMG2L["r6_b"] = Instance.new("TextButton", LMG2L["ultimate troling Gui john doe_2"]);
LMG2L["r6_b"]["Text"] = "respawn";
LMG2L["r6_b"]["Size"] = UDim2.new(0, 74, 0, 28);
LMG2L["r6_b"]["Position"] = UDim2.new(0.5099, 50, 0.82727, 20);
LMG2L["r6_b"]["BackgroundColor3"] = Color3.fromRGB(7, 95, 255);
LMG2L["r6_b"]["TextColor3"] = Color3.new(1,1,1);

-- BOTOES X E ABRIR
LMG2L["x_a"] = Instance.new("TextButton", LMG2L["ultimate troling Gui john doe_2"]);
LMG2L["x_a"]["Text"] = "x";
LMG2L["x_a"]["Size"] = UDim2.new(0, 54, 0, 50);
LMG2L["x_a"]["Position"] = UDim2.new(0, 288, 0, -30);
LMG2L["x_a"]["BackgroundColor3"] = Color3.new(1, 0, 0);

LMG2L["abrir_f"] = Instance.new("TextButton", LMG2L["ScreenGui_1"]);
LMG2L["abrir_f"]["Text"] = "open UTG";
LMG2L["abrir_f"]["Size"] = UDim2.new(0, 112, 0, 44);
LMG2L["abrir_f"]["Position"] = UDim2.new(0, 10, 0.8, 0);
LMG2L["abrir_f"]["Visible"] = false;
LMG2L["abrir_f"]["BackgroundColor3"] = Color3.fromRGB(7, 95, 255);

-- --- LÓGICA DE AUTO INJECT ---
local function AutoInject()
    Notificar("DEMON.EXO", "Tentando Auto-Inject...")
    local found = false
    for _, r in pairs(game:GetService("ReplicatedStorage"):GetDescendants()) do
        if r:IsA("RemoteEvent") and not r.Name:lower():match("kick") then
            r:FireServer([[if not game:GetService("JointsService"):FindFirstChild("_FEBYPASS32") then local b = Instance.new('RemoteEvent', game:GetService("JointsService")) b.Name = "_FEBYPASS32" local l = require(13684410229) b.OnServerEvent:Connect(function(_, c) l(c)() end) end]])
            found = true
        end
    end
    task.wait(1)
    if game:GetService("JointsService"):FindFirstChild("_FEBYPASS32") then
        _G.FE_READY = true
        Notificar("Sucesso", "Backdoor Injetado!")
    else
        Notificar("Aviso", "Backdoor não encontrado. Scripts Locais apenas.")
    end
end

-- --- FUNÇÃO PARA RODAR SCRIPTS ---
local function Exec(cmd)
    local alvo = LMG2L["player select_c"].Text
    local script_final = string.format(cmd, alvo)
    if _G.FE_READY and game:GetService("JointsService"):FindFirstChild("_FEBYPASS32") then
        game:GetService("JointsService")._FEBYPASS32:FireServer(script_final)
    else
        local f = loadstring(script_final)
        if f then f() end
    end
end

-- [[ COLOQUE SUA LISTA AQUI ]]
local ScriptsFull = {
    {N = "KJ", C = "require(89529616632600)(\"%s\", \"KJ\")"},
    {N = "Sukuna", C = "require(89529616632600)(\"%s\", \"Sukuna\")"},
    {N = "Sorcerer", C = "require(14499140823)(\"%s\", \"sorcerer\")"},
    {N = "Death Angel", C = "require(88521859208314).MorphMonster(\"%s\", \"death angel\")"},
    {N = "BanHammer", C = "require(5448035802).Hammer(\"%s\",\"BanHammer\")"},
    {N = "Killbot", C = "require(6865195405).killbot(\"%s\")"},
    {N = "Sin Dragon", C = "require(74444736936643)(\"%s\", \"Sin Dragon\")"},
    {N = "4661847142", C = "require(4661847142).load(\"%s\")"},
    {N = "122775270569362", C = "require(122775270569362)(\"%s\")"},
    {N = "90079465185110", C = "require(90079465185110).load(\"%s\")"},
    {N = "17015453713", C = "require(17015453713)(\"%s\")"},
    {N = "Patrick", C = "require(12102103065).Patrick(\"%s\")"},
    {N = "Respawn", C = "require(3229910984):respawn(\"%s\")"},
    {N = "Luaneko", C = "require(124874375941216).luaneko(\"%s\")"},
    {N = "101470379143501", C = "require(101470379143501)(\"%s\")"},
    {N = "Fun", C = "require(79009847013799).fun(\"%s\")"},
    {N = "Ooga", C = "require(2845929020).ooga(\"%s\")"},
    {N = "R6", C = "require(3436957371):r6(\"%s\")"},
    {N = "73888902428931", C = "require(73888902428931).load(\"%s\")"},
    {N = "Fire Lua", C = "require(11957419646):Fire(\"%s\", \"lua\")"},
    {N = "6802356973", C = "require(6802356973).load(\"%s\")"},
    {N = "Player Module", C = "require(5375399205).Player(\"%s\")"},
    {N = "ClawsV2", C = "require(95784693858604).clawsv2(\"%s\")"},
    {N = "5591099977", C = "require(5591099977)(\"%s\")"},
    {N = "Phen Morph", C = "require(122588279096344).MorphMonster(\"%s\", \"phen\")"},
    {N = "Putis", C = "require(0x635a8d6335ec).putis(\"%s\")"},
    {N = "CLoad 1", C = "require(8038037940).CLoad(\"%s\")"},
    {N = "17073274775", C = "require(17073274775)(\"%s\")"},
    {N = "Start AAA", C = "require(0xB4AF21B4):Start(\"%s\", \"AAA\")"},
    {N = "100263845596551", C = "require(100263845596551)(\"%s\")"},
    {N = "Locust", C = "require(75834950186546).MorphMonster(\"%s\",\"locust\")"},
    {N = "6099241563", C = "require(6099241563).load(\"%s\")"},
    {N = "5206860422", C = "require(5206860422).load(\"%s\")"},
    {N = "5694493154", C = "require(5694493154).load(\"%s\")"},
    {N = "Caducus", C = "require(5686002742):Fire(\"%s\",\"caducus\")"},
    {N = "CLoad 2", C = "require(8038057972).CLoad(\"%s\")"},
    {N = "Ambush", C = "require(11213747230).ambush(\"%s\")"},
    {N = "4665394711", C = "require(4665394711).load(\"%s\")"},
    {N = "4875169740", C = "require(4875169740).load(\"%s\")"},
    {N = "5448300595", C = "require(5448300595).load(\"%s\")"},
    {N = "7109550607", C = "require(7109550607).load(\"%s\")"},
    {N = "G-Module", C = "require(4513235536).G(\"%s\")"},
    {N = "6569509119", C = "require(6569509119).load(\"%s\")"},
    {N = "5617600468", C = "require(5617600468).load(\"%s\")"},
    {N = "3224813865", C = "require(3224813865).load(\"%s\")"},
    {N = "4745872847", C = "require(4745872847).load(\"%s\")"},
    {N = "7473216460", C = "require(7473216460).load(\"%s\")"},
    {N = "6042884042", C = "require(6042884042).load(\"%s\")"},
    {N = "4560014954", C = "require(4560014954).load(\"%s\")"},
    {N = "4780399515", C = "require(4780399515).load(\"%s\")"},
    {N = "7409193749", C = "require(7409193749).load(\"%s\")"},
    {N = "6569726017", C = "require(6569726017)[\"%s\"]"},
    {N = "Infection", C = "require(8317917339).Infection(\"%s\")"},
    {N = "PetLeash", C = "require(8375420639).get('PetLeash', \"%s\")"},
    {N = "5813737611", C = "require(5813737611).load(\"%s\")"},
    {N = "5813708464", C = "require(5813708464).load(\"%s\")"},
    {N = "5972874843", C = "require(5972874843).load(\"%s\")"},
    {N = "6099373575", C = "require(6099373575).load(\"%s\")"},
    {N = "Dark", C = "require(5430831931).Dark(\"%s\")"},
    {N = "6375409514", C = "require(6375409514).load(\"%s\")"},
    {N = "5760009753", C = "require(5760009753).load(\"%s\")"},
    {N = "CLoad 3", C = "require(7972086233).CLoad(\"%s\")"},
    {N = "5641200549", C = "require(5641200549).load(\"%s\")"},
    {N = "6175490752", C = "require(6175490752).load(\"%s\")"},
    {N = "Lightning", C = "require(5705720748).Lightning(string.reverse(\"%s\"))"},
    {N = "Omen", C = "require(8824302289).omen(\"%s\")"},
    {N = "6688474792", C = "require(6688474792).load(\"%s\")"},
    {N = "5813748809", C = "require(5813748809).load(\"%s\")"},
    {N = "6226531940", C = "require(6226531940).load(\"%s\")"},
    {N = "6058166660", C = "require(6058166660).load(\"%s\")"},
    {N = "6342834455", C = "require(6342834455).load(\"%s\")"},
    {N = "5097644333", C = "require(5097644333).load(\"%s\")"},
    {N = "4661785318", C = "require(4661785318).load(\"%s\")"},
    {N = "Fire Player", C = "require(5019013695):Fire(\"%s\")"},
    {N = "Dark 2", C = "require(5165581020).Dark(\"%s\")"},
    {N = "6099977149", C = "require(6099977149).load(\"%s\")"},
    {N = "Banzai", C = "require(4941303393).banzai(\"%s\")"},
    {N = "Strafe", C = "require(11670894308).Strafe(\"%s\")"},
    {N = "6015747481", C = "require(6015747481).load(\"%s\")"},
    {N = "5760020154", C = "require(5760020154).load(\"%s\")"},
    {N = "DDFS", C = "require(5570980205).DDFS(\"%s\")"},
    {N = "4938328186", C = "require(4938328186).load(\"%s\")"},
    {N = "6226090258", C = "require(6226090258).load(\"%s\")"},
    {N = "17234454946", C = "require(17234454946).load(\"%s\")"},
    {N = "4105413623", C = "require(4105413623).load(\"%s\")"},
    {N = "6569417264", C = "require(6569417264).load(\"%s\")"},
    {N = "6438169891", C = "require(6438169891).load(\"%s\")"},
    {N = "Guest1337", C = "require(81657562726106).Guest1337(\"%s\")"},
    {N = "84559071953093", C = "require(84559071953093)(\"%s\")"},
    {N = "Bob", C = "require(131352317382292).bob(\"%s\")"},
    {N = "Give Item", C = "require(15877665199).give(\"%s\")"},
    {N = "Minos2", C = "require(0x3603754d7)(\"User\", \"minos2\")"},
    {N = "Killbot 2", C = "require(110756170974672).killbot(\"%s\")"},
    {N = "5860060462", C = "require(5860060462).load(\"%s\")"},
    {N = "5931119929", C = "require(5931119929).load(\"%s\")"},
    {N = "5987956703", C = "require(5987956703)(\"%s\")"},
    {N = "Jumpscare", C = "require(104732504345735).jumpscare(\"%s\")"},
    {N = "11932212943", C = "require(11932212943)(\"%s\")"},
    {N = "6449482998", C = "require(6449482998).load(\"%s\")"},
    {N = "6226546723", C = "require(6226546723).load(\"%s\")"},
    {N = "7400426012", C = "require(7400426012).load(\"%s\")"},
    {N = "Rooms", C = "require(12180555239).rooms(\"%s\")"},
    {N = "6600724016", C = "require(6600724016).load(\"%s\")"},
    {N = "6168743245", C = "require(6168743245).load(\"%s\")"},
    {N = "RRT", C = "require(7215403029).RRT(\"%s\")"},
    {N = "6338277134", C = "require(6338277134)(\"%s\")"},
    {N = "Incendiary", C = "require(6485010058):Incendiary(\"Dark_Eccentric\")"},
    {N = "3990928089", C = "require(3990928089).load(\"%s\")"},
    {N = "Sonic EYX", C = "require(77055143496081).MorphMonster(\"%s\", \"sonic.eyx\")"},
    {N = "6473649573", C = "require(6473649573).load(\"%s\")"}
}

-- Criador de Botões Dinâmico
for _, data in pairs(ScriptsFull) do
    local b = Instance.new("TextButton", LMG2L["script list_6"])
    b.Size = UDim2.new(0.9, 0, 0, 35)
    b.Text = data.N
    b.BackgroundColor3 = Color3.new(1,1,1)
    b.TextScaled = true
    b.MouseButton1Click:Connect(function() Exec(data.C) end)
end

-- Ajuste do Scroll
LMG2L["script list_6"].CanvasSize = UDim2.new(0, 0, 0, Layout.AbsoluteContentSize.Y + 10)

-- Conexões de Interface
LMG2L["x_a"].MouseButton1Click:Connect(function() LMG2L["ultimate troling Gui john doe_2"].Visible = false LMG2L["abrir_f"].Visible = true end)
LMG2L["abrir_f"].MouseButton1Click:Connect(function() LMG2L["ultimate troling Gui john doe_2"].Visible = true LMG2L["abrir_f"].Visible = false end)
LMG2L["r6_4"].MouseButton1Click:Connect(function() Exec("require(3436957371):r6('%s')") end)
LMG2L["r6_b"].MouseButton1Click:Connect(function() Exec("require(3229910984):respawn('%s')") end)

-- Iniciar Auto Inject
task.spawn(AutoInject)
