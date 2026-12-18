-- xX_Xx Hub v148 - PARTE 1/2: execute ESTA primeiro. Nada aparece na tela.
-- Depois execute a PARTE 2.
getgenv().HUB_P1 = [==[
if not game:IsLoaded() then game.Loaded:Wait() end

-- ==================== VERSÃO / JOGADOR ====================
local VERSAO_HUB = "v148" -- Mude aqui para v149, v150... a cada update
local p = game.Players.LocalPlayer
local PlayerGui = p:WaitForChild("PlayerGui")
getgenv().MilkHubGen = (getgenv().MilkHubGen or 0) + 1
local GERACAO_HUB = getgenv().MilkHubGen


-- ==================== INTRO: SÓ A LOGO + NOME DO HUB ====================
do
	local introGui = Instance.new("ScreenGui")
	introGui.Name = "LorenzoIntroGui"
	introGui.DisplayOrder = 9999
	introGui.ResetOnSpawn = false
	introGui.IgnoreGuiInset = true
	introGui.Parent = PlayerGui

	-- sem fundo: só a logo e o texto aparecem por cima do jogo
	local foto = Instance.new("ImageLabel", introGui)
	foto.AnchorPoint = Vector2.new(0.5, 0.5)
	foto.Position = UDim2.new(0.5, 0, 0.45, 0)
	foto.Size = UDim2.new(0.7, 0, 0.7, 0)
	foto.BackgroundTransparency = 1
	foto.Image = "rbxassetid://137465016379895"
	foto.ScaleType = Enum.ScaleType.Fit

	local texto = Instance.new("TextLabel", introGui)
	texto.AnchorPoint = Vector2.new(0.5, 0.5)
	texto.Position = UDim2.new(0.5, 0, 0.88, 0)
	texto.Size = UDim2.new(0.8, 0, 0.1, 0)
	texto.BackgroundTransparency = 1
	texto.Text = "xX_Xx hub " .. VERSAO_HUB
	texto.TextColor3 = Color3.fromRGB(0, 0, 0)
	texto.TextStrokeColor3 = Color3.fromRGB(255, 255, 255) -- contorno branco fino: o texto preto não some em cena escura
	texto.TextStrokeTransparency = 0.3
	texto.Font = Enum.Font.GothamBold
	texto.TextScaled = true
	local limiteTexto = Instance.new("UITextSizeConstraint", texto)
	limiteTexto.MaxTextSize = 40
	limiteTexto.MinTextSize = 14

	task.wait(1.8)

	for i = 0, 1, 0.08 do
		foto.ImageTransparency = i
		texto.TextTransparency = i
		texto.TextStrokeTransparency = 0.3 + 0.7 * i
		task.wait(0.03)
	end

	introGui:Destroy()
end

-- ==================== ÁUDIO LOCAL DO HUB ====================
local SoundService = game:GetService("SoundService")
local AUDIO_FILE = "voce-nao-tem-aura.mp3"
local AUDIO_URL = "https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPO/main/voce-nao-tem-aura.mp3"

local function tocarAudioHub(volume, looped)
	task.spawn(function()
		if type(getcustomasset) ~= "function" then
			warn("Executor sem suporte a getcustomasset.")
			return
		end

		local temSistemaArquivos = (type(isfile) == "function") and (type(writefile) == "function")
		if temSistemaArquivos and not isfile(AUDIO_FILE) and AUDIO_URL ~= "" and not AUDIO_URL:find("SEU_USUARIO") then
			local okHttp, dados = pcall(function()
				return game:HttpGet(AUDIO_URL)
			end)
			if okHttp and type(dados) == "string" and #dados > 0 then
				pcall(writefile, AUDIO_FILE, dados)
			end
		end

		if type(isfile) == "function" and not isfile(AUDIO_FILE) then
			warn("Arquivo de audio nao encontrado:", AUDIO_FILE)
			return
		end

		local okAsset, assetId = pcall(getcustomasset, AUDIO_FILE)
		if not okAsset or not assetId then
			warn("Falha ao carregar custom asset do audio.")
			return
		end

		local somAntigo = SoundService:FindFirstChild("xX_Xx_Hub_AuraSound")
		if somAntigo then
			somAntigo:Destroy()
		end

		local som = Instance.new("Sound")
		som.Name = "xX_Xx_Hub_AuraSound"
		som.SoundId = assetId
		som.Volume = volume or 1
		som.Looped = looped or false
		som.Parent = SoundService

		if not som.IsLoaded then
			som.Loaded:Wait()
		end

		som:Play()
	end)
end

-- Toca o áudio assim que a intro termina
tocarAudioHub(1, false)

-- ==================== VARIÁVEIS PRINCIPAIS ====================
local Pessoas = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local Camera = Workspace.CurrentCamera
local Mouse = p:GetMouse()

if p.PlayerGui:FindFirstChild("xX_XxHub") then
	p.PlayerGui.xX_XxHub:Destroy()
end

local gui = Instance.new("ScreenGui")
gui.Name = "xX_XxHub"
gui.ResetOnSpawn = false
gui.DisplayOrder = 50
gui.Parent = p:WaitForChild("PlayerGui")

local function addCorner(parent, radius)
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, radius or 8)
	corner.Parent = parent
	return corner
end

-- ==================== FUNÇÃO DE FLING (PARADO + EM MOVIMENTO) ====================
local flingEmAndamento = false

local function FlingNoAlvo(alvoPlayer)
	if flingEmAndamento then return end

	local char = p.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	local meuHum = char and char:FindFirstChildOfClass("Humanoid")
	local alvoChar = alvoPlayer and alvoPlayer.Character
	local alvoHrp = alvoChar and alvoChar:FindFirstChild("HumanoidRootPart")
	local alvoHum = alvoChar and alvoChar:FindFirstChildOfClass("Humanoid")
	if not hrp or not meuHum or not alvoHrp or not alvoHum then
		warn("[xX_Xx Hub] fling: personagem meu ou do alvo não encontrado")
		return
	end

	flingEmAndamento = true

	task.spawn(function()
		local posRetorno = hrp.CFrame + Vector3.new(0, 25, 0)
		local alturaOriginal = Workspace.FallenPartsDestroyHeight
		local motivo = "tempo esgotado"
		pcall(function() Workspace.FallenPartsDestroyHeight = 0/0 end)

		-- força sem colisão a cada passo de física (o jogo pode resetar em partida)
		local conexaoColisao = RunService.Stepped:Connect(function()
			for _, parte in ipairs(char:GetDescendants()) do
				if parte:IsA("BasePart") then
					parte.CanCollide = false
				end
			end
		end)

		local bt = Instance.new("BodyThrust")
		bt.Force = Vector3.new(9e9, 9e9, 9e9)
		bt.Location = hrp.Position
		bt.Parent = hrp

		local function fase(offset: CFrame, rot: CFrame)
			hrp.CFrame = CFrame.new(alvoHrp.Position) * offset * rot
			hrp.AssemblyLinearVelocity = Vector3.new(9e7, 9e8, 9e7)
			hrp.AssemblyAngularVelocity = Vector3.new(9e8, 9e8, 9e8)
			RunService.Heartbeat:Wait()
		end

		pcall(function()
			Camera.CameraSubject = alvoHum
			local inicio = tick()
			local angulo = 0

			while tick() - inicio < 3.5 do
				if not hrp.Parent then motivo = "meu personagem sumiu" break end
				if not alvoHrp.Parent then motivo = "alvo sumiu" break end
				if alvoHum.Health <= 0 then motivo = "alvo morreu" break end
				-- só conta como sucesso depois de 0.4s, evita sair cedo demais
				if tick() - inicio > 0.4 and alvoHrp.AssemblyLinearVelocity.Magnitude > 400 then
					motivo = "alvo flingado"
					break
				end

				local vel = alvoHrp.AssemblyLinearVelocity
				local velH = Vector3.new(vel.X, 0, vel.Z).Magnitude

				if velH < 6 and math.abs(vel.Y) < 6 then
					angulo += 100
					fase(CFrame.new(0, 1.5, 0), CFrame.Angles(math.rad(angulo), 0, 0))
					fase(CFrame.new(0, -1.5, 0), CFrame.Angles(math.rad(angulo), 0, 0))
					fase(CFrame.new(2.25, 1.5, -2.25), CFrame.Angles(math.rad(angulo), 0, 0))
					fase(CFrame.new(-2.25, -1.5, 2.25), CFrame.Angles(math.rad(angulo), 0, 0))
				else
					local lead = alvoHum.MoveDirection * (velH / 1.25) + Vector3.new(0, vel.Y / 8, 0)
					local ws = math.max(alvoHum.WalkSpeed, 8)
					fase(CFrame.new(0, 1.5, ws) + lead, CFrame.Angles(math.rad(90), 0, 0))
					fase(CFrame.new(0, -1.5, -ws) + lead, CFrame.Angles(0, 0, 0))
					fase(CFrame.new(0, 1.5, ws) + lead, CFrame.Angles(math.rad(90), 0, 0))
					fase(CFrame.new(0, 1.5, 0) + lead, CFrame.Angles(math.rad(90), 0, 0))
					fase(CFrame.new(0, -1.5, 0) + lead, CFrame.Angles(0, 0, 0))
					fase(CFrame.new(0, -1.5, 0) + lead, CFrame.Angles(math.rad(90), 0, 0))
				end
			end
		end)

		warn("[xX_Xx Hub] fling terminou: " .. motivo)

		pcall(function() bt:Destroy() end)
		pcall(function() conexaoColisao:Disconnect() end)
		pcall(function()
			if char then
				for _, parte in ipairs(char:GetDescendants()) do
					if parte:IsA("BasePart") and parte.Name ~= "HumanoidRootPart" then
						parte.CanCollide = true
					end
				end
			end

			local t0 = tick()
			repeat
				if hrp and hrp.Parent then
					hrp.AssemblyLinearVelocity = Vector3.zero
					hrp.AssemblyAngularVelocity = Vector3.zero
					hrp.CFrame = posRetorno
				end
				RunService.Heartbeat:Wait()
			until tick() - t0 > 0.45

			if meuHum and meuHum.Parent then
				meuHum:ChangeState(Enum.HumanoidStateType.GettingUp)
				Camera.CameraSubject = meuHum
			end
		end)
		pcall(function() Workspace.FallenPartsDestroyHeight = alturaOriginal end)

		flingEmAndamento = false
	end)
end

-- ==================== VARIÁVEIS DE ESTADO ====================
local ws = 16
local jp = 50
local hitboxSize = 2
local infJumpAtivo = false
local noclipAtivo = false
local flyAtivo = false
local touchFlingAtivo = false
local espAtivo = false
local espLineAtivo = false
local travarServeAtivo = false
local transparenciaAtiva = false
local invisivelAtivo = false
local rgbBonecoAtivo = false
local painelRgbAtivo = true
local corPainelAtual = Color3.fromRGB(255, 0, 0)
local espectandoAtivo = false
local aimbotAtivo = false
local aimbotParteAlvo = "Head"
local teclaAtalho = nil
local aguardandoTecla = false
local temaAtual = "padrao"
local painelIniciarFechado = true
local caveiraVisivelAtiva = true

-- MM2 ESP & RECURSOS
local mm2AssassinoAtivo = false
local mm2XerifeAtivo = false
local mm2InocenteAtivo = false
local tpAutogunAtivo = false
local aimbotApenasAssassinoAtivo = false
local mm2AutoFarmAtivo = false
local autoKillAssassinoAtivo = false
local autoKillAllMurderAtivo = false
local executandoTpTiroRetorno = false
local mm2Boxes = {}
local mm2Tags = {}
local mm2TracerLines = {}
local originalTransparencias = {}
local tamanhosOriginaisParts = {}
local transparenciaPersonagemOriginal = {}
local estadosInvisivelExtra = {}
local espBoxes = {}
local espTags = {}
local espTracerLines = {}
local tamanhosOriginaisHrps = {}
local c00lkiddAtivo = false
local jogadorSelecionado = nil

-- VARIÁVEIS DO SISTEMA DE TP
local coordenadasMarcadas = nil
local posicaoInicioRetorno = nil
local estadoCicloTp = 1
local COORDENADA_LOBBY = Vector3.new(14.1, 516.4, -25.1)

-- ESP DA ARMA DO XERIFE CORRIGIDO
local mm2EspArmaAtivo = false
local highlightArma = nil
local tagArma = nil

local function aplicarInvisibilidadePersonagem(ativar)
	local char = p.Character
	if not char then return end

	for _, obj in pairs(char:GetDescendants()) do
		if obj:IsA("BasePart") or obj:IsA("Decal") then
			if ativar then
				if transparenciaPersonagemOriginal[obj] == nil then
					transparenciaPersonagemOriginal[obj] = obj.Transparency
				end
				obj.Transparency = 1
			elseif transparenciaPersonagemOriginal[obj] ~= nil then
				obj.Transparency = transparenciaPersonagemOriginal[obj]
			end
		elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then
			if ativar then
				if estadosInvisivelExtra[obj] == nil then
					estadosInvisivelExtra[obj] = obj.Enabled
				end
				obj.Enabled = false
			elseif estadosInvisivelExtra[obj] ~= nil then
				obj.Enabled = estadosInvisivelExtra[obj]
			end
		end
	end

	for _, item in pairs(char:GetChildren()) do
		if item:IsA("Shirt") or item:IsA("Pants") or item:IsA("ShirtGraphic") then
			if ativar then
				if estadosInvisivelExtra[item] == nil then
					estadosInvisivelExtra[item] = item.Parent
				end
				item.Parent = nil
			elseif estadosInvisivelExtra[item] ~= nil then
				item.Parent = estadosInvisivelExtra[item]
			end
		end
	end

	if not ativar then
		transparenciaPersonagemOriginal = {}
		estadosInvisivelExtra = {}
	end
end

local function detectarPapelMM2(plr)
	local char = plr.Character
	local backpack = plr:FindFirstChildOfClass("Backpack")
	local temFaca, temArma = false, false
	
	local function verificarObjeto(obj)
		if obj:IsA("Tool") then
			local nome = obj.Name:lower()
			if nome:find("knife") or nome:find("faca") then
				temFaca = true
			elseif nome:find("gun") or nome:find("revolver") or nome:find("arma") then
				temArma = true
			end
		end
	end
	
	if char then
		for _, v in pairs(char:GetChildren()) do verificarObjeto(v) end
	end
	if backpack then
		for _, v in pairs(backpack:GetChildren()) do verificarObjeto(v) end
	end
	
	if temFaca then return "Murderer"
	elseif temArma then return "Sheriff"
	end
	return "Innocent"
end

local function atualizarEspArma()
	local gunObj = nil
	for _, obj in pairs(Workspace:GetDescendants()) do
		if (obj.Name == "GunDrop" or obj.Name == "SheriffGun") and not obj:IsDescendantOf(Pessoas) then
			gunObj = obj
			break
		end
	end
	
	if mm2EspArmaAtivo and gunObj then
		local partAlvo = nil
		if gunObj:IsA("BasePart") then
			partAlvo = gunObj
		else
			partAlvo = gunObj:FindFirstChildWhichIsA("BasePart", true)
		end
		
		if partAlvo then
			if not highlightArma or highlightArma.Adornee ~= partAlvo then
				if highlightArma then highlightArma:Destroy() end
				highlightArma = Instance.new("Highlight")
				highlightArma.Name = "ESP_Arma_Highlight"
				highlightArma.FillColor = Color3.fromRGB(255, 255, 0)
				highlightArma.OutlineColor = Color3.fromRGB(255, 255, 0)
				highlightArma.FillTransparency = 0.3
				highlightArma.OutlineTransparency = 0
				highlightArma.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
				highlightArma.Adornee = partAlvo
				highlightArma.Parent = partAlvo
			end
			
			if not tagArma or tagArma.Parent ~= partAlvo then
				if tagArma then tagArma:Destroy() end
				tagArma = Instance.new("BillboardGui")
				tagArma.Size = UDim2.new(0, 150, 0, 30)
				tagArma.StudsOffset = Vector3.new(0, 2, 0)
				tagArma.AlwaysOnTop = true
				tagArma.Adornee = partAlvo
				
				local lbl = Instance.new("TextLabel", tagArma)
				lbl.Size = UDim2.new(1, 0, 1, 0)
				lbl.BackgroundTransparency = 1
				lbl.Text = "🔫 ARMA DO XERIFE"
				lbl.TextColor3 = Color3.fromRGB(255, 255, 0)
				lbl.TextStrokeTransparency = 0
				lbl.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
				lbl.Font = Enum.Font.Code
				lbl.TextSize = 13
				tagArma.Parent = partAlvo
			end
		end
	else
		if highlightArma then highlightArma:Destroy() highlightArma = nil end
		if tagArma then tagArma:Destroy() tagArma = nil end
	end
end

-- ==================== DESENHO EM UI (no lugar da Drawing) ====================
-- No celular a Drawing sai deslocada pra esquerda e pra baixo (no seu print, ~36px, o tamanho da barra
-- do Roblox). Aqui as linhas e o círculo são Frames num ScreenGui com IgnoreGuiInset = true, que usa o
-- MESMO espaço de coordenadas do WorldToViewportPoint: ficam exatamente em cima do alvo.
-- Mesma interface da Drawing (From/To/Color/Thickness/Transparency/Visible/Position/Radius/Filled/Remove).
do
	local antiga = PlayerGui:FindFirstChild("xX_XxDesenho")
	if antiga then antiga:Destroy() end

	local camada = Instance.new("ScreenGui")
	camada.Name = "xX_XxDesenho"
	camada.IgnoreGuiInset = true
	camada.ResetOnSpawn = false
	camada.DisplayOrder = 10 -- abaixo do painel do hub (50)
	camada.Parent = PlayerGui

	local function semToque(obj)
		obj.Active = false
		pcall(function() obj.Interactable = false end)
	end

	-- objeto com a interface da Drawing: só mexe no Frame quando o valor realmente mudou
	local function criarProxy(estado, atualizar)
		return setmetatable({}, {
			__index = estado,
			__newindex = function(_, chave, valor)
				if estado[chave] == valor then return end
				estado[chave] = valor
				atualizar(chave)
			end,
		})
	end

	getgenv().MilkNovaLinha = function()
		local quadro = Instance.new("Frame")
		quadro.AnchorPoint = Vector2.new(0.5, 0.5)
		quadro.BackgroundColor3 = Color3.new(1, 1, 1)
		quadro.BorderSizePixel = 0
		quadro.Visible = false
		semToque(quadro)
		quadro.Parent = camada

		local estado = {
			From = Vector2.zero, To = Vector2.zero, Color = Color3.new(1, 1, 1),
			Thickness = 1, Transparency = 1, Visible = false,
		}
		function estado.Remove()
			quadro:Destroy()
		end

		local function atualizar(chave)
			if chave == "From" or chave == "To" or chave == "Thickness" then
				local d = estado.To - estado.From
				quadro.Position = UDim2.fromOffset((estado.From.X + estado.To.X) / 2, (estado.From.Y + estado.To.Y) / 2)
				quadro.Size = UDim2.fromOffset(d.Magnitude, estado.Thickness)
				quadro.Rotation = math.deg(math.atan2(d.Y, d.X))
			elseif chave == "Color" then
				quadro.BackgroundColor3 = estado.Color
			elseif chave == "Transparency" then
				quadro.BackgroundTransparency = 1 - estado.Transparency
			elseif chave == "Visible" then
				quadro.Visible = estado.Visible
			end
		end
		return criarProxy(estado, atualizar)
	end

	getgenv().MilkNovoCirculo = function()
		local quadro = Instance.new("Frame")
		quadro.AnchorPoint = Vector2.new(0.5, 0.5)
		quadro.BackgroundTransparency = 1
		quadro.BorderSizePixel = 0
		quadro.Visible = false
		semToque(quadro)
		local canto = Instance.new("UICorner")
		canto.CornerRadius = UDim.new(0.5, 0)
		canto.Parent = quadro
		local traco = Instance.new("UIStroke")
		traco.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
		traco.Parent = quadro
		quadro.Parent = camada

		local estado = {
			Position = Vector2.zero, Radius = 150, Color = Color3.new(1, 1, 1),
			Thickness = 1, Transparency = 1, Filled = false, Visible = false,
		}
		function estado.Remove()
			quadro:Destroy()
		end

		local function atualizar(chave)
			if chave == "Position" then
				quadro.Position = UDim2.fromOffset(estado.Position.X, estado.Position.Y)
			elseif chave == "Radius" then
				quadro.Size = UDim2.fromOffset(estado.Radius * 2, estado.Radius * 2)
			elseif chave == "Color" then
				traco.Color = estado.Color
				quadro.BackgroundColor3 = estado.Color
			elseif chave == "Thickness" then
				traco.Thickness = estado.Thickness
			elseif chave == "Transparency" or chave == "Filled" then
				traco.Transparency = 1 - estado.Transparency
				quadro.BackgroundTransparency = estado.Filled and (1 - estado.Transparency) or 1
			elseif chave == "Visible" then
				quadro.Visible = estado.Visible
			end
		end
		return criarProxy(estado, atualizar)
	end
end

-- FOV AIMBOT
local fovCircle = getgenv().MilkNovoCirculo()
fovCircle.Visible = false
fovCircle.Transparency = 0.7
fovCircle.Thickness = 2
fovCircle.Color = Color3.fromRGB(255, 0, 0)
fovCircle.Filled = false
fovCircle.Radius = 150
fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

-- ==================== JANELA PRINCIPAL ====================
local f = Instance.new("Frame", gui)
f.Size = UDim2.new(0, 480, 0, 300)
f.AnchorPoint = Vector2.new(0.5, 0.5)
f.Position = UDim2.new(0.5, 0, 0.5, 0)
f.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
f.BorderSizePixel = 0
f.Active = true
f.Draggable = true
f.Visible = not painelIniciarFechado
f.ZIndex = 2
addCorner(f, 12)

local strokeMain = Instance.new("UIStroke", f)
strokeMain.Thickness = 2
strokeMain.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
strokeMain.Color = Color3.fromRGB(255, 0, 0)

local titulo = Instance.new("TextLabel", f)
titulo.Size = UDim2.new(1, -40, 0, 30)
titulo.Position = UDim2.new(0, 10, 0, 5)
titulo.Text = "xX_Xx Hub " .. VERSAO_HUB
titulo.Font = Enum.Font.Code
titulo.TextSize = 16
titulo.TextColor3 = Color3.fromRGB(255, 0, 0)
titulo.TextXAlignment = Enum.TextXAlignment.Left
titulo.BackgroundTransparency = 1
titulo.ZIndex = 4

local fechar = Instance.new("TextButton", f)
fechar.Size = UDim2.new(0, 24, 0, 24)
fechar.Position = UDim2.new(1, -30, 0, 5)
fechar.Text = "✕"
fechar.Font = Enum.Font.GothamBold
fechar.TextSize = 13
fechar.TextColor3 = Color3.fromRGB(255, 0, 0)
fechar.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
fechar.BorderSizePixel = 0
addCorner(fechar, 6)
fechar.ZIndex = 4

-- ==================== ÁREA DE CONTEÚDO ====================
local function criarAreaConteudo()
	local sc = Instance.new("ScrollingFrame", f)
	sc.Size = UDim2.new(1, -115, 1, -45)
	sc.Position = UDim2.new(0, 10, 0, 38)
	sc.BackgroundTransparency = 1
	sc.ScrollBarThickness = 4
	sc.Visible = false
	sc.ZIndex = 4
	return sc
end

local abaJogador = criarAreaConteudo()
abaJogador.CanvasSize = UDim2.new(0, 0, 0, 720)
abaJogador.Visible = true

local abaLista = criarAreaConteudo()
abaLista.CanvasSize = UDim2.new(0, 0, 0, 300)

local abaScripts = criarAreaConteudo()
abaScripts.CanvasSize = UDim2.new(0, 0, 0, 400)

local abaMm2 = criarAreaConteudo()
abaMm2.CanvasSize = UDim2.new(0, 0, 0, 560)

local abaInuteis = criarAreaConteudo()
abaInuteis.CanvasSize = UDim2.new(0, 0, 0, 300)

local abaConfig = criarAreaConteudo()
abaConfig.CanvasSize = UDim2.new(0, 0, 0, 585)

-- ==================== PAINEL DAS ABAS ====================
local sidebar = Instance.new("Frame", f)
sidebar.Size = UDim2.new(0, 95, 1, -45)
sidebar.Position = UDim2.new(1, -105, 0, 38)
sidebar.BackgroundTransparency = 1
sidebar.ZIndex = 4

local function criarAbaBtn(txt, yPos)
	local b = Instance.new("TextButton", sidebar)
	b.Size = UDim2.new(1, 0, 0, 24)
	b.Position = UDim2.new(0, 0, 0, yPos)
	b.Text = txt
	b.Font = Enum.Font.Code
	b.TextSize = 8
	b.TextColor3 = Color3.fromRGB(200, 150, 150)
	b.BackgroundTransparency = 0.2
	b.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	b.BorderSizePixel = 0
	b.ZIndex = 5
	addCorner(b, 6)
	return b
end

local abaJogadorBtn = criarAbaBtn("Jogador", 0)
abaJogadorBtn.BackgroundTransparency = 0.1
abaJogadorBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
abaJogadorBtn.TextColor3 = Color3.fromRGB(255, 255, 255)

local abaListaBtn = criarAbaBtn("Pessoas", 26)
local abaScriptsBtn = criarAbaBtn("Scripts", 52)
local abaMm2Btn = criarAbaBtn("Murder Mystery", 78)
local abaInuteisBtn = criarAbaBtn("Coisas legais👍💪", 104)
local abaConfigBtn = criarAbaBtn("Configurar", 130)

local function mudarAba(ativa)
	abaJogador.Visible = (ativa == 1)
	abaLista.Visible = (ativa == 2)
	abaScripts.Visible = (ativa == 3)
	abaMm2.Visible = (ativa == 4)
	abaInuteis.Visible = (ativa == 5)
	abaConfig.Visible = (ativa == 6)

	abaJogadorBtn.BackgroundColor3 = (ativa == 1) and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	abaJogadorBtn.TextColor3 = (ativa == 1) and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(200, 150, 150)

	abaListaBtn.BackgroundColor3 = (ativa == 2) and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	abaListaBtn.TextColor3 = (ativa == 2) and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(200, 150, 150)

	abaScriptsBtn.BackgroundColor3 = (ativa == 3) and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	abaScriptsBtn.TextColor3 = (ativa == 3) and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(200, 150, 150)

	abaMm2Btn.BackgroundColor3 = (ativa == 4) and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	abaMm2Btn.TextColor3 = (ativa == 4) and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(200, 150, 150)

	abaInuteisBtn.BackgroundColor3 = (ativa == 5) and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	abaInuteisBtn.TextColor3 = (ativa == 5) and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(200, 150, 150)

	abaConfigBtn.BackgroundColor3 = (ativa == 6) and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	abaConfigBtn.TextColor3 = (ativa == 6) and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(200, 150, 150)
end

abaJogadorBtn.MouseButton1Click:Connect(function() mudarAba(1) end)
abaListaBtn.MouseButton1Click:Connect(function() mudarAba(2) end)
abaScriptsBtn.MouseButton1Click:Connect(function() mudarAba(3) end)
abaMm2Btn.MouseButton1Click:Connect(function() mudarAba(4) end)
abaInuteisBtn.MouseButton1Click:Connect(function() mudarAba(5) end)
abaConfigBtn.MouseButton1Click:Connect(function() mudarAba(6) end)

local todosBotoes = {}
local function criarBtn(parent, txt, pos, size)
	local b = Instance.new("TextButton", parent)
	b.Size = size or UDim2.new(1, 0, 0, 28)
	b.Position = pos
	b.Text = txt
	b.Font = Enum.Font.Code
	b.TextSize = 10
	b.TextColor3 = Color3.fromRGB(255, 200, 200)
	b.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	b.BorderSizePixel = 0
	b.ZIndex = 5
	addCorner(b, 6)
	table.insert(todosBotoes, b)
	return b
end

-- ==================== BOTÃO DA CAVEIRA (HST) ====================
local titleButton = Instance.new("ImageButton", gui)
titleButton.Name = "ImageButtonHST"
titleButton.Position = UDim2.new(0.5, -40, 0, 5)
titleButton.Size = UDim2.new(0, 80, 0, 80)
titleButton.BackgroundTransparency = 1
titleButton.Image = "rbxassetid://116269572976664"
titleButton.ScaleType = Enum.ScaleType.Fit
titleButton.Active = true
titleButton.Draggable = true
titleButton.ZIndex = 10
titleButton.Visible = true

titleButton.MouseButton1Click:Connect(function()
	f.Visible = not f.Visible
end)

-- ==================== APLICAÇÃO DE TEMAS ====================
local function definirFundoTema(idImagem)
	local fundo = f:FindFirstChild("FundoTema")
	if not idImagem then
		if fundo then fundo.Visible = false end
		return
	end
	if not fundo then
		fundo = Instance.new("ImageLabel")
		fundo.Name = "FundoTema"
		fundo.Size = UDim2.new(1, 0, 1, 0)
		fundo.BackgroundTransparency = 1
		fundo.ScaleType = Enum.ScaleType.Crop
		fundo.ImageTransparency = 0.45
		fundo.ZIndex = 3
		fundo.Active = false
		addCorner(fundo, 12)
		fundo.Parent = f
	end
	fundo.Image = "rbxassetid://" .. idImagem
	fundo.Visible = true
end

local function aplicarTema(nomeTema)
	temaAtual = nomeTema
	definirFundoTema(nil)
	for _, btn in pairs(todosBotoes) do
		btn.BackgroundTransparency = 0
	end
	painelRgbAtivo = false
	if nomeTema == "hacker" then
		corPainelAtual = Color3.fromRGB(0, 255, 0)
		f.BackgroundColor3 = Color3.fromRGB(5, 15, 5)
		strokeMain.Color = Color3.fromRGB(0, 255, 0)
		titulo.TextColor3 = Color3.fromRGB(0, 255, 0)
		titulo.Font = Enum.Font.Code
		for _, btn in pairs(todosBotoes) do
			btn.BackgroundColor3 = Color3.fromRGB(0, 25, 0)
			btn.TextColor3 = Color3.fromRGB(0, 255, 0)
			btn.Font = Enum.Font.Code
		end
	elseif nomeTema == "minecraft" then
		corPainelAtual = Color3.fromRGB(60, 39, 24)
		f.BackgroundColor3 = Color3.fromRGB(116, 82, 58)
		strokeMain.Color = Color3.fromRGB(60, 39, 24)
		titulo.TextColor3 = Color3.fromRGB(255, 255, 255)
		titulo.Font = Enum.Font.GothamBold
		for _, btn in pairs(todosBotoes) do
			btn.BackgroundColor3 = Color3.fromRGB(139, 139, 139)
			btn.TextColor3 = Color3.fromRGB(255, 255, 255)
			btn.Font = Enum.Font.GothamBold
		end
	elseif nomeTema == "tubers93" then
		corPainelAtual = Color3.fromRGB(255, 0, 51)
		f.BackgroundColor3 = Color3.fromRGB(10, 0, 0)
		strokeMain.Color = Color3.fromRGB(255, 0, 51)
		titulo.TextColor3 = Color3.fromRGB(255, 0, 51)
		titulo.Font = Enum.Font.SourceSansBold
		for _, btn in pairs(todosBotoes) do
			btn.BackgroundColor3 = Color3.fromRGB(40, 0, 0)
			btn.TextColor3 = Color3.fromRGB(255, 0, 51)
			btn.Font = Enum.Font.SourceSansBold
		end
	elseif nomeTema == "cachorro" then
		corPainelAtual = Color3.fromRGB(255, 170, 0)
		f.BackgroundColor3 = Color3.fromRGB(25, 15, 5)
		strokeMain.Color = Color3.fromRGB(255, 170, 0)
		titulo.TextColor3 = Color3.fromRGB(255, 170, 0)
		titulo.Font = Enum.Font.GothamBold
		definirFundoTema("113988232400641")
		for _, btn in pairs(todosBotoes) do
			btn.BackgroundColor3 = Color3.fromRGB(50, 30, 10)
			btn.BackgroundTransparency = 0.35
			btn.TextColor3 = Color3.fromRGB(255, 210, 130)
			btn.Font = Enum.Font.GothamBold
		end
	elseif nomeTema == "hst" then
		corPainelAtual = Color3.fromRGB(255, 255, 255)
		f.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
		strokeMain.Color = Color3.fromRGB(255, 255, 255)
		titulo.TextColor3 = Color3.fromRGB(255, 255, 255)
		titulo.Font = Enum.Font.GothamBold
		definirFundoTema("137794428472423")
		for _, btn in pairs(todosBotoes) do
			btn.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
			btn.BackgroundTransparency = 0.35
			btn.TextColor3 = Color3.fromRGB(255, 255, 255)
			btn.Font = Enum.Font.GothamBold
		end
	elseif nomeTema == "padrao" then
		painelRgbAtivo = true
		f.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
		titulo.Font = Enum.Font.Code
		for _, btn in pairs(todosBotoes) do
			btn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
			btn.TextColor3 = Color3.fromRGB(255, 200, 200)
			btn.Font = Enum.Font.Code
		end
	end
end

-- ==================== ABA COISAS LEGAIS 👍💪 ====================
local tpMarcaLocalBtn = criarBtn(abaInuteis, "Marca local de tp", UDim2.new(0, 0, 0, 0))
local tpEscolhidoBtn = criarBtn(abaInuteis, "TP até local escolhido", UDim2.new(0, 0, 0, 35))

tpMarcaLocalBtn.MouseButton1Click:Connect(function()
	local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
	if hrp then
		coordenadasMarcadas = hrp.CFrame
		local pos = hrp.Position
		tpMarcaLocalBtn.Text = string.format("X: %.1f, Y: %.1f, Z: %.1f", pos.X, pos.Y, pos.Z)
		tpMarcaLocalBtn.TextColor3 = Color3.fromRGB(0, 255, 0)
	end
end)

tpEscolhidoBtn.MouseButton1Click:Connect(function()
	local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
	if not hrp then return end
	
	if estadoCicloTp == 1 then
		if coordenadasMarcadas then
			posicaoInicioRetorno = hrp.CFrame
			hrp.CFrame = coordenadasMarcadas
			tpEscolhidoBtn.Text = "Voltar a local de início"
			estadoCicloTp = 2
		end
	elseif estadoCicloTp == 2 then
		if posicaoInicioRetorno then
			hrp.CFrame = posicaoInicioRetorno
			tpEscolhidoBtn.Text = "TP até local escolhido"
			estadoCicloTp = 3
		else
			estadoCicloTp = 1
			tpEscolhidoBtn.Text = "TP até local escolhido"
		end
	elseif estadoCicloTp == 3 then
		if coordenadasMarcadas then
			posicaoInicioRetorno = hrp.CFrame
			hrp.CFrame = coordenadasMarcadas
			tpEscolhidoBtn.Text = "Voltar a local de início"
			estadoCicloTp = 2
		end
	end
end)

-- ==================== ABA MURDER MYSTERY (MM2) ====================
local tpAutogunBtn = criarBtn(abaMm2, "TP Autogun: OFF", UDim2.new(0, 0, 0, 105))
local espArmaBtn = criarBtn(abaMm2, "ESP da Arma do Xerife: OFF", UDim2.new(0, 0, 0, 140))
local killAllFacaBtn = criarBtn(abaMm2, "Puxar Hitbox p/ Mim (Murder Kill All)", UDim2.new(0, 0, 0, 175))
local aimbotAssassinoBtn = criarBtn(abaMm2, "Aimbot Apenas no Assassino: OFF", UDim2.new(0, 0, 0, 210))
local mm2AutoFarmBtn = criarBtn(abaMm2, "Auto Farm: OFF", UDim2.new(0, 0, 0, 245))
local autoKillAssassinoBtn = criarBtn(abaMm2, "Auto Kill Assassino: OFF", UDim2.new(0, 0, 0, 280))
local autoKillAllMurderBtn = criarBtn(abaMm2, "Auto Kill All Murder: OFF", UDim2.new(0, 0, 0, 315))
local tpLobbyBtn = criarBtn(abaMm2, "TP até lobby", UDim2.new(0, 0, 0, 350))

killAllFacaBtn.BackgroundColor3 = Color3.fromRGB(150, 0, 0)

tpLobbyBtn.MouseButton1Click:Connect(function()
	local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
	if hrp then
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
		hrp.CFrame = CFrame.new(COORDENADA_LOBBY)
	end
end)

do
	local mm2ChamsBtn = criarBtn(abaMm2, "ESP Chams: OFF", UDim2.new(0, 0, 0, 0))

	-- um toque liga (ou desliga) assassino + xerife + inocente de uma vez
	mm2ChamsBtn.MouseButton1Click:Connect(function()
		local v = not (mm2AssassinoAtivo and mm2XerifeAtivo and mm2InocenteAtivo)
		mm2AssassinoAtivo, mm2XerifeAtivo, mm2InocenteAtivo = v, v, v
		mm2ChamsBtn.Text = v and "ESP Chams: ON" or "ESP Chams: OFF"
		mm2ChamsBtn.BackgroundColor3 = v and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	end)
end

-- TP AUTOGUN (novo): xerife morre -> detecta a arma -> vai, pega e volta
-- Só age se EU estiver vivo, fora do lobby e dentro do mapa da partida.
do
	local RAIO_LOBBY = 150   -- studs ao redor do lobby onde NÃO pega
	local MARGEM_MAPA = 80   -- studs de folga em volta do mapa da partida
	local TEMPO_MAX = 3      -- segundos tentando pegar antes de desistir
	local MAX_TENTATIVAS = 3 -- por arma caída (evita ficar indo e voltando sem parar)

	local sessaoGun = 0
	local ocupado = false
	local gunAtual = nil
	local tentativas = setmetatable({}, { __mode = "k" })

	local function getRoot()
		local char = p.Character
		return char and char:FindFirstChild("HumanoidRootPart")
	end

	-- vivo de verdade: checado na hora, a cada vez (não depende do evento Died)
	local function vivo()
		local char = p.Character
		local h = char and char:FindFirstChildOfClass("Humanoid")
		return h ~= nil and h.Health > 0 and h:GetState() ~= Enum.HumanoidStateType.Dead
	end

	local function hasTool(name)
		local char = p.Character
		local bp = p:FindFirstChildOfClass("Backpack")
		return (char and char:FindFirstChild(name) ~= nil)
			or (bp and bp:FindFirstChild(name) ~= nil)
			or false
	end

	-- lobby = perto da coordenada do lobby OU chão embaixo dos pés é de algo chamado "lobby"
	local function noLobby(root)
		if (root.Position - COORDENADA_LOBBY).Magnitude < RAIO_LOBBY then return true end
		local params = RaycastParams.new()
		params.FilterType = Enum.RaycastFilterType.Exclude
		params.FilterDescendantsInstances = { p.Character }
		local r = Workspace:Raycast(root.Position, Vector3.new(0, -30, 0), params)
		local a = r and r.Instance
		while a and a ~= Workspace do
			if a.Name:lower():find("lobby") then return true end
			a = a.Parent
		end
		return false
	end

	-- mapa da partida (modelo com CoinContainer que não é o lobby) + caixa dele, com cache
	local mapaCache, mapaCaixa, mapaCaixaT, mapaBuscaT = nil, nil, 0, 0
	local function caixaDoMapa()
		if not (mapaCache and mapaCache.Parent and mapaCache:FindFirstChild("CoinContainer")) then
			mapaCache, mapaCaixa = nil, nil
			if os.clock() - mapaBuscaT < 1 then return nil end
			mapaBuscaT = os.clock()
			local function serve(v)
				return v:IsA("Model") and not v.Name:lower():find("lobby") and v:FindFirstChild("CoinContainer") ~= nil
			end
			for _, v in ipairs(Workspace:GetChildren()) do
				if serve(v) then mapaCache = v break end
			end
			if not mapaCache then
				for _, v in ipairs(Workspace:GetChildren()) do
					if v:IsA("Folder") then
						for _, w in ipairs(v:GetChildren()) do
							if serve(w) then mapaCache = w break end
						end
					end
					if mapaCache then break end
				end
			end
			if not mapaCache then return nil end
		end
		if not mapaCaixa or os.clock() - mapaCaixaT > 3 then
			local ok, cf, size = pcall(function() return mapaCache:GetBoundingBox() end)
			if ok then
				mapaCaixa = { cf = cf, size = size }
				mapaCaixaT = os.clock()
			end
		end
		return mapaCaixa
	end

	-- true = estou jogando a rodada: vivo + fora do lobby + dentro do mapa
	local function naRodada()
		if not vivo() then return false end
		local root = getRoot()
		if not root then return false end
		if noLobby(root) then return false end
		local caixa = caixaDoMapa()
		if caixa then
			local rel = caixa.cf:PointToObjectSpace(root.Position)
			return math.abs(rel.X) <= caixa.size.X / 2 + MARGEM_MAPA
				and math.abs(rel.Y) <= caixa.size.Y / 2 + MARGEM_MAPA
				and math.abs(rel.Z) <= caixa.size.Z / 2 + MARGEM_MAPA
		end
		return true -- sem mapa encontrado: vale só a checagem de lobby acima
	end

	local function parteDaArma(obj)
		if not obj or not obj.Parent then return nil end
		if obj:IsA("BasePart") then return obj end
		return obj:FindFirstChildWhichIsA("BasePart", true)
	end

	local function pegar(obj, minha)
		if ocupado or not obj or not obj.Parent then return end
		if (tentativas[obj] or 0) >= MAX_TENTATIVAS then return end
		-- murderer ou quem já tem a arma não precisa
		if hasTool("Gun") or hasTool("Knife") then return end
		if not naRodada() then return end

		local root = getRoot()
		if not root then return end

		ocupado = true
		tentativas[obj] = (tentativas[obj] or 0) + 1
		local voltar = root.CFrame
		local inicio = os.clock()

		while getgenv().MilkGun
			and sessaoGun == minha
			and obj.Parent
			and not hasTool("Gun")
			and vivo()
			and os.clock() - inicio < TEMPO_MAX do
			root = getRoot()
			local parte = parteDaArma(obj)
			if not root then break end
			if parte then
				root.AssemblyLinearVelocity = Vector3.zero
				root.AssemblyAngularVelocity = Vector3.zero
				root.CFrame = parte.CFrame
				if firetouchinterest then
					pcall(function()
						firetouchinterest(root, parte, 0)
						firetouchinterest(root, parte, 1)
					end)
				end
			end
			RunService.Heartbeat:Wait() -- 1 frame por tentativa: o mais rápido possível
		end

		-- volta pro lugar de antes (só se ainda estiver vivo)
		root = getRoot()
		if root and vivo() then
			root.AssemblyLinearVelocity = Vector3.zero
			root.AssemblyAngularVelocity = Vector3.zero
			root.CFrame = voltar
		end
		ocupado = false
	end

	-- detecção instantânea: o xerife morre, a GunDrop aparece e já dispara
	local geracao = (getgenv().MilkGunGen or 0) + 1
	getgenv().MilkGunGen = geracao
	if getgenv().MilkGunConn then pcall(function() getgenv().MilkGunConn:Disconnect() end) end
	getgenv().MilkGunConn = Workspace.DescendantAdded:Connect(function(d)
		if getgenv().MilkGunGen ~= geracao then return end
		if d.Name == "GunDrop" and (d:IsA("BasePart") or d:IsA("Model")) then
			gunAtual = d
			if getgenv().MilkGun then
				task.spawn(pegar, d, sessaoGun)
			end
		end
	end)

	local function iniciarLoop()
		sessaoGun += 1
		local minha = sessaoGun
		-- arma que já estava caída quando ligou
		if not (gunAtual and gunAtual.Parent) then
			gunAtual = Workspace:FindFirstChild("GunDrop", true)
		end
		-- reforço caso o evento não dispare
		task.spawn(function()
			while getgenv().MilkGun and sessaoGun == minha do
				task.wait(0.05)
				if gunAtual and gunAtual.Parent then
					pegar(gunAtual, minha)
				end
			end
		end)
	end

	-- executar o hub de novo derruba o loop antigo
	getgenv().MilkGun = false

	getgenv().MilkGunSet = function(v)
		v = v and true or false
		getgenv().MilkGun = v
		tpAutogunAtivo = v
		tpAutogunBtn.Text = v and "TP Autogun: ON" or "TP Autogun: OFF"
		tpAutogunBtn.BackgroundColor3 = v and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
		if v then
			iniciarLoop()
		else
			sessaoGun += 1
		end
	end

	tpAutogunBtn.MouseButton1Click:Connect(function()
		getgenv().MilkGunSet(not getgenv().MilkGun)
	end)
end

espArmaBtn.MouseButton1Click:Connect(function()
	mm2EspArmaAtivo = not mm2EspArmaAtivo
	espArmaBtn.Text = mm2EspArmaAtivo and "ESP da Arma do Xerife: ON" or "ESP da Arma do Xerife: OFF"
	espArmaBtn.BackgroundColor3 = mm2EspArmaAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if not mm2EspArmaAtivo then
		atualizarEspArma()
	end
end)

-- (o handler do botão Auto Farm agora fica dentro do bloco "AUTO FARM (novo)" abaixo)

autoKillAssassinoBtn.MouseButton1Click:Connect(function()
	autoKillAssassinoAtivo = not autoKillAssassinoAtivo
	autoKillAssassinoBtn.Text = autoKillAssassinoAtivo and "Auto Kill Assassino: ON" or "Auto Kill Assassino: OFF"
	autoKillAssassinoBtn.BackgroundColor3 = autoKillAssassinoAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
end)

autoKillAllMurderBtn.MouseButton1Click:Connect(function()
	autoKillAllMurderAtivo = not autoKillAllMurderAtivo
	autoKillAllMurderBtn.Text = autoKillAllMurderAtivo and "Auto Kill All Murder: ON" or "Auto Kill All Murder: OFF"
	autoKillAllMurderBtn.BackgroundColor3 = autoKillAllMurderAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
end)

-- AUTO FARM (novo) + TP ATÉ MAPA
do
	if getgenv().MilkFarmCleanup then pcall(getgenv().MilkFarmCleanup) end
	getgenv().MilkFarm = false

	local cloneref = cloneref or function(x) return x end
	local TweenService = cloneref(game:GetService("TweenService"))
	local SPEED = 22          -- studs/s. mais alto = mais rápido, mais risco
	local DIST_COLETA = 3     -- studs: chegou perto assim, já coleta e parte pra próxima
	local TEMPO_IGNORAR = 2.5 -- segundos ignorando uma moeda já coletada (o servidor demora a removê-la)
	local conexoes = {}
	local sessao = 0

	-- Lobby nunca conta como mapa (pelo nome e pela posição)
	local function ehLobby(modelo)
		if modelo.Name:lower():find("lobby") then return true end
		local ok, pivo = pcall(function() return modelo:GetPivot().Position end)
		if ok and (pivo - COORDENADA_LOBBY).Magnitude < 150 then return true end
		return false
	end

	-- exigeMoedas = true: só o mapa da partida (tem CoinContainer)
	-- exigeMoedas = false: aceita também modelo com Spawns
	local function acharMapa(exigeMoedas)
		local function serve(v)
			if not v:IsA("Model") or ehLobby(v) then return false end
			if v:FindFirstChild("CoinContainer") then return true end
			return (not exigeMoedas) and v:FindFirstChild("Spawns") ~= nil
		end
		for _, v in ipairs(Workspace:GetChildren()) do
			if serve(v) then return v end
		end
		-- alguns jogos guardam o mapa dentro de uma pasta
		for _, v in ipairs(Workspace:GetChildren()) do
			if v:IsA("Folder") then
				for _, w in ipairs(v:GetChildren()) do
					if serve(w) then return w end
				end
			end
		end
		return nil
	end

	local function moedaMaisPerto(container, root, visitadas)
		local agora = os.clock()
		for moeda, t in pairs(visitadas) do
			if agora - t > TEMPO_IGNORAR or not moeda.Parent then
				visitadas[moeda] = nil
			end
		end
		local melhor, melhorDist = nil, math.huge
		for _, c in ipairs(container:GetChildren()) do
			if c:IsA("BasePart") and c.Name == "Coin_Server" and not visitadas[c] then
				local d = (c.Position - root.Position).Magnitude
				if d < melhorDist then
					melhor, melhorDist = c, d
				end
			end
		end
		return melhor
	end

	local function pararFarm()
		sessao += 1
		getgenv().MilkFarm = false
		mm2AutoFarmAtivo = false
		for _, c in ipairs(conexoes) do
			pcall(function() c:Disconnect() end)
		end
		table.clear(conexoes)
		mm2AutoFarmBtn.Text = "Auto Farm: OFF"
		mm2AutoFarmBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
		if not noclipAtivo then
			local char = p.Character
			if char then
				for _, part in ipairs(char:GetChildren()) do
					if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
						part.CanCollide = true
					end
				end
			end
		end
	end
	getgenv().MilkFarmCleanup = pararFarm

	local function iniciarFarm()
		if getgenv().MilkFarm then return end
		getgenv().MilkFarm = true
		mm2AutoFarmAtivo = true
		sessao += 1
		local minha = sessao
		mm2AutoFarmBtn.Text = "Auto Farm: ON"
		mm2AutoFarmBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)

		table.insert(conexoes, RunService.Stepped:Connect(function()
			local char = p.Character
			if not char then return end
			for _, part in ipairs(char:GetDescendants()) do
				if part:IsA("BasePart") then part.CanCollide = false end
			end
		end))

		local function ativo()
			return getgenv().MilkFarm and sessao == minha
		end

		task.spawn(function()
			local visitadas = {}
			local mapa = nil

			while ativo() do
				task.wait() -- 1 frame: reage na hora quando aparece moeda nova

				local char = p.Character
				local root = char and char:FindFirstChild("HumanoidRootPart")
				local h = char and char:FindFirstChildOfClass("Humanoid")
				if not root or not h or h.Health <= 0 then
					task.wait(0.2)
					continue
				end

				-- procura o mapa só quando não tem um válido guardado (evita varrer o Workspace todo frame)
				if not (mapa and mapa.Parent and mapa:FindFirstChild("CoinContainer")) then
					mapa = acharMapa(true)
					if not mapa then
						task.wait(0.3)
						continue
					end
				end

				local container = mapa:FindFirstChild("CoinContainer")
				local moeda = container and moedaMaisPerto(container, root, visitadas)
				if not moeda then continue end

				local dist = (moeda.Position - root.Position).Magnitude
				local tween = TweenService:Create(
					root,
					TweenInfo.new(math.max(dist / SPEED, 0.05), Enum.EasingStyle.Linear),
					{ CFrame = CFrame.new(moeda.Position) }
				)
				tween:Play()

				local inicio = os.clock()
				while tween.PlaybackState == Enum.PlaybackState.Playing
					and moeda.Parent and root.Parent and ativo()
					and os.clock() - inicio < 15 do
					-- chegou perto: coleta já e vai pra próxima, sem esperar o tween terminar
					if (root.Position - moeda.Position).Magnitude <= DIST_COLETA then
						break
					end
					task.wait()
				end
				tween:Cancel()

				if moeda.Parent and root.Parent and firetouchinterest then
					pcall(function()
						firetouchinterest(root, moeda, 0)
						firetouchinterest(root, moeda, 1)
					end)
				end
				visitadas[moeda] = os.clock()
				-- pausa curta e variável entre moedas (menos robótico, menos chance de kick)
				task.wait(0.12 + math.random() * 0.18)
			end
			if sessao == minha then pararFarm() end
		end)
	end

	mm2AutoFarmBtn.MouseButton1Click:Connect(function()
		if getgenv().MilkFarm then pararFarm() else iniciarFarm() end
	end)
	getgenv().MilkFarmIniciar = iniciarFarm

	-- ===== TP ATÉ MAPA =====
	local function esperarMapa(tempo)
		local t = os.clock()
		while os.clock() - t < tempo do
			-- primeiro o mapa da partida (CoinContainer); só depois aceita modelo com Spawns
			local m = acharMapa(true) or acharMapa(false)
			if m then return m end
			task.wait(0.5)
		end
		return nil
	end

	local ocupadoTp = false
	getgenv().MilkTpMapa = function()
		if ocupadoTp then return end
		ocupadoTp = true
		pcall(function()
			local mapa = esperarMapa(20)
			if not mapa then
				warn("[xX_Xx Hub] sem mapa ativo")
				return
			end
			print("[xX_Xx Hub] tp mapa: " .. mapa:GetFullName())

			local char = p.Character or p.CharacterAdded:Wait()
			local root = char:WaitForChild("HumanoidRootPart", 5)
			if not root then return end

			local pos
			local lista = {}
			local spawns = mapa:FindFirstChild("Spawns")
			if spawns then
				for _, s in ipairs(spawns:GetChildren()) do
					if s:IsA("BasePart") then table.insert(lista, s) end
				end
			end

			if #lista > 0 then
				pos = lista[math.random(1, #lista)].Position + Vector3.new(0, 4, 0)
			else
				local cf, size = mapa:GetBoundingBox()
				pos = cf.Position + Vector3.new(0, size.Y / 2 + 5, 0)
			end

			root.AssemblyLinearVelocity = Vector3.zero
			root.CFrame = CFrame.new(pos)
		end)
		ocupadoTp = false
	end

	-- botão na aba MM2: divide a linha com o "TP até lobby"
	tpLobbyBtn.Size = UDim2.new(0.5, -4, 0, 28)
	local tpMapaBtn = criarBtn(abaMm2, "TP até mapa", UDim2.new(0.5, 4, 0, 350), UDim2.new(0.5, -4, 0, 28))
	tpMapaBtn.MouseButton1Click:Connect(function()
		getgenv().MilkTpMapa()
	end)
end

-- FUNÇÃO AUXILIAR PARA EQUIPAR ARMA DO XERIFE
local function ehArmaXerife(tool)
	if not tool or not tool:IsA("Tool") then return false end
	local nome = tool.Name:lower()
	return tool.Name == "Gun" or nome:find("gun") or nome:find("revolver") or nome:find("arma")
end

local function obterOuEquiparArma(meuChar, hum)
	local backpack = p:FindFirstChildOfClass("Backpack")
	local tool = meuChar:FindFirstChildOfClass("Tool")
	if ehArmaXerife(tool) then
		return tool
	end
	if backpack then
		for _, item in pairs(backpack:GetChildren()) do
			if ehArmaXerife(item) then
				hum:EquipTool(item)
				task.wait(0.08)
				return meuChar:FindFirstChildOfClass("Tool") or item
			end
		end
	end
	return nil
end

local function pegarTronco(char)
	return char and (char:FindFirstChild("UpperTorso") or char:FindFirstChild("Torso") or char:FindFirstChild("HumanoidRootPart"))
end

local function buscarAssassinoVivo()
	for _, plr in pairs(Pessoas:GetPlayers()) do
		if plr ~= p and plr.Character and detectarPapelMM2(plr) == "Murderer" then
			local alvoHum = plr.Character:FindFirstChildOfClass("Humanoid")
			local alvoPart = plr.Character:FindFirstChild("HumanoidRootPart")
				or plr.Character:FindFirstChild("UpperTorso")
				or plr.Character:FindFirstChild("Torso")
			if alvoHum and alvoHum.Health > 0 and alvoPart then
				return plr, alvoHum, alvoPart
			end
		end
	end
	return nil, nil, nil
end

-- ==================== TIRO DIRETO + PREDIÇÃO (NOVO) ====================
local Stats = game:GetService("Stats")
local ATRASO_EXTRA = 0.05 -- sobe se o tiro passa ATRÁS do assassino, desce se passa NA FRENTE

local miraSilenciosa = nil   -- Vector3 da mira prevista (só durante o tiro)
local parteSilenciosa = nil  -- parte do assassino (para Mouse.Target)

-- Fallback: faz o jogo ler Mouse.Hit / Mouse.Target apontando pro assassino durante o tiro
pcall(function()
	if type(hookmetamethod) ~= "function" then return end
	local wrap = newcclosure or function(fn) return fn end
	local antigoIndex
	antigoIndex = hookmetamethod(game, "__index", wrap(function(self, key)
		if miraSilenciosa and self == Mouse and not (checkcaller and checkcaller()) then
			if key == "Hit" then
				return CFrame.new(miraSilenciosa)
			elseif key == "Target" and parteSilenciosa then
				return parteSilenciosa
			end
		end
		return antigoIndex(self, key)
	end))
end)

local function pegarPing(): number
	local ok, v = pcall(function()
		return Stats.Network.ServerStatsItem["Data Ping"]:GetValue()
	end)
	if ok and type(v) == "number" then
		return v / 1000
	end
	return 0.1
end

-- HISTÓRICO DE POSIÇÃO: mede a velocidade real dos jogadores (AssemblyLinearVelocity de gente
-- replicada vem picada/zerada e faz a mira errar). Não cria locals no escopo principal.
do
	getgenv().MilkAimHist = {}
	if getgenv().MilkAimHistConn then pcall(function() getgenv().MilkAimHistConn:Disconnect() end) end
	getgenv().MilkAimHistConn = RunService.Heartbeat:Connect(function()
		local agora = os.clock()
		local hist = getgenv().MilkAimHist
		for _, plr in ipairs(Pessoas:GetPlayers()) do
			if plr ~= p then
				local char = plr.Character
				local reg = hist[plr]
				if not reg or reg.char ~= char then
					reg = { char = char, s = {} }
					hist[plr] = reg
				end
				local t = char and pegarTronco(char)
				if t then
					local am = reg.s
					am[#am + 1] = { agora, t.Position }
					while #am > 1 and agora - am[1][1] > 0.35 do
						table.remove(am, 1)
					end
				end
			end
		end
	end)

	-- devolve (velocidade medida, estável?). estável = false se mudou de direção na janela.
	getgenv().MilkAimVel = function(plr)
		local reg = getgenv().MilkAimHist[plr]
		if not reg then return nil end
		local am = reg.s
		local n = #am
		if n < 3 then return nil end

		local novo = am[n]
		local i = n
		while i > 1 and novo[1] - am[i - 1][1] <= 0.2 do i = i - 1 end
		local velho = am[i]
		local dt = novo[1] - velho[1]
		if dt < 0.08 then return nil end

		local v = (novo[2] - velho[2]) / dt

		local estavel = true
		local meio = am[math.floor((i + n) / 2)]
		local dt1, dt2 = meio[1] - velho[1], novo[1] - meio[1]
		if dt1 > 0.03 and dt2 > 0.03 then
			local v1 = Vector3.new((meio[2].X - velho[2].X) / dt1, 0, (meio[2].Z - velho[2].Z) / dt1)
			local v2 = Vector3.new((novo[2].X - meio[2].X) / dt2, 0, (novo[2].Z - meio[2].Z) / dt2)
			if v1.Magnitude > 4 and v2.Magnitude > 4 and v1.Unit:Dot(v2.Unit) < 0.5 then
				estavel = false
			end
		end
		return v, estavel
	end
end

-- Onde o assassino vai estar quando o tiro chegar (correndo, pulando, ou os dois).
-- Devolve (posição prevista, estável?)
local function preverPosicaoAssassino(alvoChar, alvoHum)
	local tronco = pegarTronco(alvoChar)
	if not tronco then return nil end

	local plr = Pessoas:GetPlayerFromCharacter(alvoChar)
	local vMedida, estavel = nil, true
	if plr and getgenv().MilkAimVel then
		vMedida, estavel = getgenv().MilkAimVel(plr)
	end

	local vel = tronco.AssemblyLinearVelocity
	local velH
	if vMedida then
		velH = Vector3.new(vMedida.X, 0, vMedida.Z)
	else
		velH = Vector3.new(vel.X, 0, vel.Z)
		if velH.Magnitude < 1 and alvoHum.MoveDirection.Magnitude > 0 then
			velH = alvoHum.MoveDirection * alvoHum.WalkSpeed
		end
		estavel = true
	end

	local t = math.max(pegarPing() + ATRASO_EXTRA, 0)
	local pos = tronco.Position + velH * t

	if alvoHum.FloorMaterial == Enum.Material.Air then
		local vy = vMedida and vMedida.Y or vel.Y
		local dy = vy * t - 0.5 * Workspace.Gravity * t * t
		pos += Vector3.new(0, math.clamp(dy, -6, 6), 0)
	end

	return pos, estavel
end

-- Atira direto, sem depender de toque na tela
local function dispararArmaDireto(arma, origem: Vector3, alvoPos: Vector3, alvoParte)
	miraSilenciosa = alvoPos
	parteSilenciosa = alvoParte

	-- remote novo: Gun.Shoot
	local shoot = arma:FindFirstChild("Shoot")
	if shoot and shoot:IsA("RemoteEvent") then
		pcall(function()
			shoot:FireServer(CFrame.new(origem), CFrame.new(alvoPos))
		end)
	end

	-- remote antigo: Gun.KnifeLocal.CreateBeam.RemoteFunction
	local kl = arma:FindFirstChild("KnifeLocal")
	local cb = kl and kl:FindFirstChild("CreateBeam")
	local rf = cb and cb:FindFirstChild("RemoteFunction")
	if rf then
		task.spawn(function()
			pcall(function()
				rf:InvokeServer(1, alvoPos, "AH2")
			end)
		end)
	end

	-- Activate com o hook do Mouse.Hit ativo (cobre o caso dos nomes de remote terem mudado)
	pcall(function() arma:Activate() end)

	task.delay(0.35, function()
		miraSilenciosa = nil
		parteSilenciosa = nil
	end)
end

-- ==================== AIMBOT ASSASSINO (ATIRA AUTOMÁTICO) ====================
local cooldownAimbotAssassino = 0
local AIMBOT_EXIGE_LINHA_LIVRE = true -- true = não atira se tiver parede entre você e o assassino

aimbotAssassinoBtn.MouseButton1Click:Connect(function()
	aimbotApenasAssassinoAtivo = not aimbotApenasAssassinoAtivo
	aimbotAssassinoBtn.Text = aimbotApenasAssassinoAtivo and "Aimbot Apenas no Assassino: ON" or "Aimbot Apenas no Assassino: OFF"
	aimbotAssassinoBtn.BackgroundColor3 = aimbotApenasAssassinoAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	fovCircle.Visible = aimbotApenasAssassinoAtivo or aimbotAtivo
end)

task.spawn(function()
	while getgenv().MilkHubGen == GERACAO_HUB do
		task.wait(0.05)

		if not aimbotApenasAssassinoAtivo or executandoTpTiroRetorno or tick() < cooldownAimbotAssassino then
			continue
		end

		local meuChar = p.Character
		local hrp = meuChar and meuChar:FindFirstChild("HumanoidRootPart")
		local meuHum = meuChar and meuChar:FindFirstChildOfClass("Humanoid")
		if not hrp or not meuHum or meuHum.Health <= 0 then continue end

		-- Só atira se você for o Xerife/Herói (tem arma)
		if detectarPapelMM2(p) ~= "Sheriff" then continue end

		local alvoPlr, alvoHum, alvoPart = buscarAssassinoVivo()
		if not alvoPlr or not alvoHum or not alvoPart then continue end

		local prev, estavel = preverPosicaoAssassino(alvoPlr.Character, alvoHum)
		if not prev then continue end

		-- câmera sempre a atual (o jogo pode trocar a câmera, e a guardada no início fica velha)
		local cam = Workspace.CurrentCamera
		if not cam then continue end

		-- 1) o assassino precisa estar NA TELA agora: na frente da câmera e dentro da janela
		local telaPos, naTela = cam:WorldToViewportPoint(alvoPart.Position)
		if not naTela or telaPos.Z <= 0 then continue end

		-- 2) e VISÍVEL: nenhuma parede entre a câmera e ele (cabeça, tronco ou raiz)
		local paramsVisao = RaycastParams.new()
		paramsVisao.FilterType = Enum.RaycastFilterType.Exclude
		paramsVisao.FilterDescendantsInstances = { meuChar, alvoPlr.Character }
		local camPos = cam.CFrame.Position
		local visivel = false
		for _, nomeParte in ipairs({ "Head", "UpperTorso", "Torso", "HumanoidRootPart" }) do
			local parteVisao = alvoPlr.Character:FindFirstChild(nomeParte)
			if parteVisao and not Workspace:Raycast(camPos, parteVisao.Position - camPos, paramsVisao) then
				visivel = true
				break
			end
		end
		if not visivel then continue end

		-- alvo mudando de direção: espera estabilizar (até 0.5s; depois atira mesmo assim)
		if estavel == false then
			local desde = getgenv().MilkAimInstavel or os.clock()
			getgenv().MilkAimInstavel = desde
			if os.clock() - desde < 0.5 then continue end
		else
			getgenv().MilkAimInstavel = nil
		end

		-- e sem parede entre a minha arma e o ponto previsto (desligue com AIMBOT_EXIGE_LINHA_LIVRE = false)
		if AIMBOT_EXIGE_LINHA_LIVRE then
			local origemTiro = hrp.Position + Vector3.new(0, 1.5, 0)
			if Workspace:Raycast(origemTiro, prev - origemTiro, paramsVisao) then
				continue
			end
		end

		-- só AGORA (assassino visível) a arma é equipada. Fora disso você equipa/desequipa à vontade.
		local arma = obterOuEquiparArma(meuChar, meuHum)
		if not arma then continue end

		if arma.Parent ~= meuChar then
			pcall(function() meuHum:EquipTool(arma) end)
			task.wait(0.08)
		end

		dispararArmaDireto(arma, hrp.Position + Vector3.new(0, 1.5, 0), prev, pegarTronco(alvoPlr.Character))
		cooldownAimbotAssassino = tick() + 0.5
	end
end)

-- ==================== AUTO KILL ASSASSINO (TIRO DIRETO + PREDIÇÃO) ====================
local cooldownTiro = 0

task.spawn(function()
	while getgenv().MilkHubGen == GERACAO_HUB do
		task.wait(0.03)

		if not autoKillAssassinoAtivo or executandoTpTiroRetorno or tick() < cooldownTiro then
			continue
		end

		local meuChar = p.Character
		local hrp = meuChar and meuChar:FindFirstChild("HumanoidRootPart")
		local meuHum = meuChar and meuChar:FindFirstChildOfClass("Humanoid")
		if not hrp or not meuHum or meuHum.Health <= 0 then continue end

		local alvoPlr, alvoHum, alvoPart = buscarAssassinoVivo()
		if not alvoPlr or not alvoHum or not alvoPart then continue end

		local arma = obterOuEquiparArma(meuChar, meuHum)
		if not arma then continue end

		executandoTpTiroRetorno = true
		local posOriginal = hrp.CFrame

		pcall(function()
			local alvoChar = alvoPlr.Character
			local prev = preverPosicaoAssassino(alvoChar, alvoHum)
			if not prev then return end

			local params = RaycastParams.new()
			params.FilterType = Enum.RaycastFilterType.Exclude
			params.FilterDescendantsInstances = { meuChar, alvoChar }

			local origem = hrp.Position + Vector3.new(0, 1.5, 0)
			local bloqueado = Workspace:Raycast(origem, prev - origem, params) ~= nil
			local teleportou = false

			-- parede no caminho: vai para trás do assassino só nesse caso
			if bloqueado then
				local dir = (prev - hrp.Position).Unit
				local posTiro = prev - dir * 8
				hrp.AssemblyLinearVelocity = Vector3.zero
				hrp.AssemblyAngularVelocity = Vector3.zero
				hrp.CFrame = CFrame.lookAt(posTiro, prev)
				teleportou = true
				origem = posTiro + Vector3.new(0, 1.5, 0)
				task.wait(0.05)
				prev = preverPosicaoAssassino(alvoChar, alvoHum) or prev
			end

			if arma.Parent ~= meuChar then
				meuHum:EquipTool(arma)
				task.wait(0.08)
			end

			dispararArmaDireto(arma, origem, prev, pegarTronco(alvoChar))

			if teleportou then
				task.wait(0.12)
			end
		end)

		pcall(function()
			if hrp and hrp.Parent then
				hrp.AssemblyLinearVelocity = Vector3.zero
				hrp.AssemblyAngularVelocity = Vector3.zero
				hrp.CFrame = posOriginal
			end
		end)

		cooldownTiro = tick() + 0.45
		executandoTpTiroRetorno = false
	end
end)

-- SISTEMA DE AUTO KILL ALL MURDER (SE VOCÊ FOR O ASSASSINO)
task.spawn(function()
	while getgenv().MilkHubGen == GERACAO_HUB do
		task.wait(0.04)
		if autoKillAllMurderAtivo then
			pcall(function()
				local meuChar = p.Character
				local hrp = meuChar and meuChar:FindFirstChild("HumanoidRootPart")
				local hum = meuChar and meuChar:FindFirstChildOfClass("Humanoid")
				if not hrp or not hum or hum.Health <= 0 then return end

				local meuPapel = detectarPapelMM2(p)
				if meuPapel == "Murderer" then
					local tool = meuChar:FindFirstChildOfClass("Tool")
					if not tool then
						for _, item in pairs(p.Backpack:GetChildren()) do
							if item:IsA("Tool") and (item.Name:lower():find("knife") or item.Name:lower():find("faca")) then
								item.Parent = meuChar
								tool = item
								break
							end
						end
					end

					if tool then
						for _, plr in pairs(Pessoas:GetPlayers()) do
							if plr ~= p and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
								local alvHrp = plr.Character.HumanoidRootPart
								alvHrp.CFrame = hrp.CFrame * CFrame.new(0, 0, -2)
								alvHrp.CanCollide = false
							end
						end
						tool:Activate()
					end
				end
			end)
		end
	end
end)

killAllFacaBtn.MouseButton1Click:Connect(function()
	pcall(function()
		local meuChar = p.Character
		if not meuChar or not meuChar:FindFirstChild("HumanoidRootPart") then return end
		local hrp = meuChar.HumanoidRootPart
		local tool = meuChar:FindFirstChildOfClass("Tool")
		if not tool then
			local backpack = p:FindFirstChildOfClass("Backpack")
			if backpack then
				for _, item in pairs(backpack:GetChildren()) do
					if item:IsA("Tool") and (item.Name:lower():find("knife") or item.Name:lower():find("faca")) then
						tool = item
						tool.Parent = meuChar
						break
					end
				end
			end
		end
		for _, plr in pairs(Pessoas:GetPlayers()) do
			if plr ~= p and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
				local alvHrp = plr.Character.HumanoidRootPart
				alvHrp.CFrame = hrp.CFrame * CFrame.new(0, 0, -2)
				alvHrp.CanCollide = false
			end
		end
		task.wait(0.1)
		if tool and tool.Parent == meuChar then
			tool:Activate()
		end
	end)
end)

-- ==================== MM2: KILL AURA / AUTO LANÇAR FACA / BOTÕES NA TELA (NOVO) ====================
-- Tudo dentro de uma função própria para não estourar o limite de variáveis locais do script.
xpcall(function()
	local MM2Novo = { killAura = false, autoFaca = false, ocupado = false }

	-- ===== AJUSTES =====
	local KILL_AURA_ALCANCE = 45   -- studs: distância máxima para a Kill Aura agir
	local KILL_AURA_CONE = 0.3     -- 1 = só bem na frente | 0 = meio círculo | -1 = 360°
	local FACA_ALCANCE = 120       -- studs: distância máxima do arremesso
	local FACA_CONE = 0.5          -- cone de "na frente" do arremesso (0.5 = ~60° pra cada lado)
	local VELOCIDADE_FACA = 90     -- studs/s: sobe se a faca passa ATRÁS do alvo, desce se passa NA FRENTE
	local COOLDOWN_FACA = 1.0      -- segundos entre arremessos

	local function ehFaca(tool)
		if not tool or not tool:IsA("Tool") then return false end
		local nome = tool.Name:lower()
		return nome:find("knife") ~= nil or nome:find("faca") ~= nil
	end

	local function pegarFaca(meuChar)
		for _, v in ipairs(meuChar:GetChildren()) do
			if ehFaca(v) then return v end
		end
		local bp = p:FindFirstChildOfClass("Backpack")
		if bp then
			for _, v in ipairs(bp:GetChildren()) do
				if ehFaca(v) then return v end
			end
		end
		return nil
	end

	local function equiparFaca(faca, meuHum)
		if faca.Parent ~= meuHum.Parent then
			pcall(function() meuHum:EquipTool(faca) end)
			task.wait(0.08)
		end
	end

	-- Acha o jogador mais próximo que está NA FRENTE do assassino
	local function acharAlvoNaFrente(hrp, meuChar, alcance, minDot, exigeLinhaLivre)
		local look = hrp.CFrame.LookVector
		look = Vector3.new(look.X, 0, look.Z)
		if look.Magnitude < 0.01 then return nil end
		look = look.Unit

		local melhor, melhorDist = nil, math.huge
		for _, plr in ipairs(Pessoas:GetPlayers()) do
			if plr ~= p and plr.Character then
				local h = plr.Character:FindFirstChildOfClass("Humanoid")
				local t = pegarTronco(plr.Character)
				if h and t and h.Health > 0 then
					local delta = t.Position - hrp.Position
					local dist = delta.Magnitude
					if dist <= alcance and dist < melhorDist then
						local flat = Vector3.new(delta.X, 0, delta.Z)
						local dot = 1
						if flat.Magnitude > 0.5 then
							dot = look:Dot(flat.Unit)
						end
						if dot >= minDot then
							local livre = true
							if exigeLinhaLivre then
								local params = RaycastParams.new()
								params.FilterType = Enum.RaycastFilterType.Exclude
								params.FilterDescendantsInstances = { meuChar, plr.Character }
								local o = hrp.Position + Vector3.new(0, 1.5, 0)
								livre = Workspace:Raycast(o, t.Position - o, params) == nil
							end
							if livre then
								melhor, melhorDist = plr, dist
							end
						end
					end
				end
			end
		end
		return melhor
	end

	-- Posição prevista do alvo daqui a "t" segundos (correndo e/ou pulando)
	local function preverEm(alvoChar, alvoHum, t)
		local tronco = pegarTronco(alvoChar)
		if not tronco then return nil end
		local vel = tronco.AssemblyLinearVelocity
		local velH = Vector3.new(vel.X, 0, vel.Z)
		if velH.Magnitude < 1 and alvoHum.MoveDirection.Magnitude > 0 then
			velH = alvoHum.MoveDirection * alvoHum.WalkSpeed
		end
		local pos = tronco.Position + velH * t
		if alvoHum.FloorMaterial == Enum.Material.Air then
			local dy = vel.Y * t - 0.5 * Workspace.Gravity * t * t
			pos += Vector3.new(0, math.clamp(dy, -6, 6), 0)
		end
		return pos
	end

	-- Arremessa a faca direto pelo remote (sem depender de toque na tela)
	local function lancarFaca(faca, origem, alvoPos, alvoParte)
		miraSilenciosa = alvoPos
		parteSilenciosa = alvoParte
		local enviados = 0
		for _, d in ipairs(faca:GetDescendants()) do
			if d:IsA("RemoteEvent") and d.Name:lower():find("throw") then
				pcall(function()
					d:FireServer(CFrame.new(origem), CFrame.new(alvoPos))
				end)
				enviados += 1
			end
		end
		task.delay(0.35, function()
			miraSilenciosa = nil
			parteSilenciosa = nil
		end)
		return enviados > 0
	end

	-- ===================== KILL AURA MURDER 🗡️ =====================
	-- Alguém na frente: teleporta pra trás da pessoa, esfaqueia e volta pro lugar de origem.
	task.spawn(function()
		local cooldown = 0
		while getgenv().MilkHubGen == GERACAO_HUB do
			task.wait(0.05)
			if not MM2Novo.killAura or MM2Novo.ocupado or tick() < cooldown then continue end

			local meuChar = p.Character
			local hrp = meuChar and meuChar:FindFirstChild("HumanoidRootPart")
			local meuHum = meuChar and meuChar:FindFirstChildOfClass("Humanoid")
			if not hrp or not meuHum or meuHum.Health <= 0 then continue end
			if detectarPapelMM2(p) ~= "Murderer" then continue end

			local alvoPlr = acharAlvoNaFrente(hrp, meuChar, KILL_AURA_ALCANCE, KILL_AURA_CONE, false)
			if not alvoPlr then continue end

			local faca = pegarFaca(meuChar)
			if not faca then continue end

			MM2Novo.ocupado = true
			local posOriginal = hrp.CFrame

			pcall(function()
				equiparFaca(faca, meuHum)
				local alvoChar = alvoPlr.Character
				local alvoHum = alvoChar and alvoChar:FindFirstChildOfClass("Humanoid")
				local inicio = tick()
				local proximoGolpe = inicio + 0.08

				while MM2Novo.killAura
					and tick() - inicio < 0.9
					and meuHum.Health > 0
					and alvoHum and alvoHum.Health > 0 do

					local tronco = pegarTronco(alvoChar)
					if not tronco then break end

					-- fica 2.2 studs atrás do alvo, olhando pra ele (acompanha o movimento)
					local posAtras = (tronco.CFrame * CFrame.new(0, 0, 2.2)).Position
					hrp.AssemblyLinearVelocity = Vector3.zero
					hrp.AssemblyAngularVelocity = Vector3.zero
					hrp.CFrame = CFrame.lookAt(posAtras, Vector3.new(tronco.Position.X, posAtras.Y, tronco.Position.Z))

					if tick() >= proximoGolpe then
						pcall(function() faca:Activate() end)
						proximoGolpe = tick() + 0.25
					end

					RunService.Heartbeat:Wait()
				end
			end)

			pcall(function()
				if hrp and hrp.Parent then
					hrp.AssemblyLinearVelocity = Vector3.zero
					hrp.AssemblyAngularVelocity = Vector3.zero
					hrp.CFrame = posOriginal
				end
			end)

			cooldown = tick() + 0.3
			MM2Novo.ocupado = false
		end
	end)

	-- ===================== AUTO LANÇAR FACA 🔪 =====================
	-- Alguém na frente (e visível): equipa a faca e arremessa na posição prevista do alvo.
	task.spawn(function()
		local cooldown = 0
		while getgenv().MilkHubGen == GERACAO_HUB do
			task.wait(0.05)
			if not MM2Novo.autoFaca or MM2Novo.ocupado or tick() < cooldown then continue end

			local meuChar = p.Character
			local hrp = meuChar and meuChar:FindFirstChild("HumanoidRootPart")
			local meuHum = meuChar and meuChar:FindFirstChildOfClass("Humanoid")
			if not hrp or not meuHum or meuHum.Health <= 0 then continue end
			if detectarPapelMM2(p) ~= "Murderer" then continue end
]==]
print("[xX_Xx Hub] Parte 1 carregada. Agora execute a Parte 2.")
-- xX_Xx Hub v148 - PARTE 2/2: execute DEPOIS da Parte 1.
local P1 = getgenv().HUB_P1
if type(P1) ~= "string" then
	warn("[xX_Xx Hub] Execute a PARTE 1 primeiro.")
	return
end
local P2 = [==[

			local alvoPlr = acharAlvoNaFrente(hrp, meuChar, FACA_ALCANCE, FACA_CONE, true)
			if not alvoPlr then continue end

			local alvoChar = alvoPlr.Character
			local alvoHum = alvoChar and alvoChar:FindFirstChildOfClass("Humanoid")
			local alvoTronco = alvoChar and pegarTronco(alvoChar)
			if not alvoHum or not alvoTronco then continue end

			-- se a Kill Aura está ligada e o alvo está perto, deixa a Kill Aura cuidar dele
			if MM2Novo.killAura and (alvoTronco.Position - hrp.Position).Magnitude <= KILL_AURA_ALCANCE then
				continue
			end

			local faca = pegarFaca(meuChar)
			if not faca then continue end

			local origem = hrp.Position + Vector3.new(0, 1.5, 0)

			-- predição iterativa: tempo de voo da faca + ping
			local pos = alvoTronco.Position
			for _ = 1, 3 do
				local t = (pos - origem).Magnitude / VELOCIDADE_FACA + pegarPing()
				pos = preverEm(alvoChar, alvoHum, t) or pos
			end

			-- confirma que a posição prevista também está sem parede no caminho
			local params = RaycastParams.new()
			params.FilterType = Enum.RaycastFilterType.Exclude
			params.FilterDescendantsInstances = { meuChar, alvoChar }
			if Workspace:Raycast(origem, pos - origem, params) then continue end

			equiparFaca(faca, meuHum)
			lancarFaca(faca, origem, pos, alvoTronco)
			cooldown = tick() + COOLDOWN_FACA
		end
	end)

	-- ===================== MENU (ABA MURDER MYSTERY) + BOTÕES NA TELA =====================
	abaMm2.CanvasSize = UDim2.new(0, 0, 0, 980)

	local function criarRotulo(txt, y)
		local l = Instance.new("TextLabel", abaMm2)
		l.Size = UDim2.new(1, 0, 0, 20)
		l.Position = UDim2.new(0, 0, 0, y)
		l.Text = txt
		l.Font = Enum.Font.Code
		l.TextSize = 11
		l.TextColor3 = Color3.fromRGB(255, 255, 0)
		l.BackgroundTransparency = 1
		l.ZIndex = 5
		return l
	end

	local function visual(btn, textoBase, ligado)
		btn.Text = textoBase .. (ligado and ": ON" or ": OFF")
		btn.BackgroundColor3 = ligado and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	end

	-- Setters: mudam a função, o botão do menu e (por polling) o botão na tela
	local function setAimbot(v)
		aimbotApenasAssassinoAtivo = v
		visual(aimbotAssassinoBtn, "Aimbot Apenas no Assassino", v)
		fovCircle.Visible = aimbotApenasAssassinoAtivo or aimbotAtivo
	end
	local function setAutoKill(v)
		autoKillAssassinoAtivo = v
		visual(autoKillAssassinoBtn, "Auto Kill Assassino", v)
	end
	local function setKillAll(v)
		autoKillAllMurderAtivo = v
		visual(autoKillAllMurderBtn, "Auto Kill All Murder", v)
	end
	local function setTpAutogun(v)
		local ligar = getgenv().MilkGunSet
		if ligar then ligar(v) end
	end

	criarRotulo("--- BOTÕES NA TELA: XERIFE ---", 382)
	local btnTelaAimbot = criarBtn(abaMm2, "🎯 Botão na tela: Aimbot Apenas no Assassino: OFF", UDim2.new(0, 0, 0, 404))
	local btnTelaAutoKill = criarBtn(abaMm2, "🎯☠️ Botão na tela: Auto Kill Assassino: OFF", UDim2.new(0, 0, 0, 439))
	local btnTelaAutogun = criarBtn(abaMm2, "🔫 Botão na tela: TP Autogun: OFF", UDim2.new(0, 0, 0, 474))
	local btnMoveisXerife = criarBtn(abaMm2, "Botões móveis (Xerife): OFF", UDim2.new(0, 0, 0, 509))

	criarRotulo("--- ASSASSINO ---", 549)
	local killAuraBtn = criarBtn(abaMm2, "🗡️ Kill Aura Murder: OFF", UDim2.new(0, 0, 0, 571))
	local autoFacaBtn = criarBtn(abaMm2, "🔪 Auto Lançar Faca: OFF", UDim2.new(0, 0, 0, 606))
	local btnTelaFaca = criarBtn(abaMm2, "🔪 Botão na tela: Tacar a Faca: OFF", UDim2.new(0, 0, 0, 641))
	local btnTelaKillAll = criarBtn(abaMm2, "☠️🔪 Botão na tela: Auto Kill Murder All: OFF", UDim2.new(0, 0, 0, 676))
	local btnTelaAura = criarBtn(abaMm2, "🗡️ Botão na tela: Kill Aura Murder: OFF", UDim2.new(0, 0, 0, 711))
	local btnMoveisAssassino = criarBtn(abaMm2, "Botões móveis (Assassino): OFF", UDim2.new(0, 0, 0, 746))

	criarRotulo("--- GERAL ---", 782)
	local btnTelaLobby = criarBtn(abaMm2, "Botão na tela: TP até o lobby: OFF", UDim2.new(0, 0, 0, 804))
	local btnTelaMapa = criarBtn(abaMm2, "Botão na tela: TP até mapa: OFF", UDim2.new(0, 0, 0, 839))
	local btnTelaFarm = criarBtn(abaMm2, "💰 Botão na tela: Auto Farm: OFF", UDim2.new(0, 0, 0, 874))
	local btnMoveisGeral = criarBtn(abaMm2, "Botões móveis (Geral): OFF", UDim2.new(0, 0, 0, 909))


	local function setKillAura(v)
		MM2Novo.killAura = v
		visual(killAuraBtn, "🗡️ Kill Aura Murder", v)
	end
	local function setAutoFaca(v)
		MM2Novo.autoFaca = v
		visual(autoFacaBtn, "🔪 Auto Lançar Faca", v)
	end

	killAuraBtn.MouseButton1Click:Connect(function() setKillAura(not MM2Novo.killAura) end)
	autoFacaBtn.MouseButton1Click:Connect(function() setAutoFaca(not MM2Novo.autoFaca) end)

	-- Botões flutuantes (arrastáveis quando "Botões móveis" do grupo está ON)
	local flutuantes = {}
	local moveis = { xerife = false, assassino = false, geral = false }

	local function criarFlutuante(icone, grupo, indice, pegar, alternar)
		local b = Instance.new("TextButton")
		b.Name = "BotaoFlutuanteMM2"
		b.Size = UDim2.new(0, 58, 0, 58)
		local colunaX = -72
		if grupo == "assassino" then
			colunaX = -138
		elseif grupo == "geral" then
			colunaX = -204
		end
		b.Position = UDim2.new(1, colunaX, 0, 60 + (indice - 1) * 64)
		if type(icone) == "table" then
			b.Text = ""
			local img = Instance.new("ImageLabel")
			img.Name = "Icone"
			img.BackgroundTransparency = 1
			img.AnchorPoint = Vector2.new(0.5, 0.5)
			img.Position = UDim2.new(0.5, 0, 0.5, 0)
			img.Size = UDim2.new(0.7, 0, 0.7, 0)
			img.Image = "rbxassetid://" .. icone.imagem
			img.ScaleType = Enum.ScaleType.Fit
			img.ZIndex = 21
			img.Active = false
			img.Parent = b
		else
			b.Text = icone
		end
		b.TextScaled = true
		b.Font = Enum.Font.GothamBold
		b.TextColor3 = Color3.fromRGB(255, 255, 255)
		b.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
		b.BorderSizePixel = 0
		b.Active = true
		b.Draggable = false
		b.ZIndex = 20
		b.Visible = false
		b.Parent = gui

		local c = Instance.new("UICorner", b)
		c.CornerRadius = UDim.new(0.5, 0)
		local st = Instance.new("UIStroke", b)
		st.Color = Color3.fromRGB(255, 0, 0)
		st.Thickness = 2

		b.MouseButton1Click:Connect(function()
			if moveis[grupo] then return end -- modo mover: toque não liga/desliga
			if pegar then
				alternar(not pegar())
			else
				alternar()
			end
		end)

		local fl = { btn = b, grupo = grupo, pegar = pegar }
		table.insert(flutuantes, fl)
		return fl
	end

	local flAimbot = criarFlutuante("🎯", "xerife", 1,
		function() return aimbotApenasAssassinoAtivo end, setAimbot)
	local flAutoKill = criarFlutuante("🎯☠️", "xerife", 2,
		function() return autoKillAssassinoAtivo end, setAutoKill)
	local flAutogun = criarFlutuante("🔫", "xerife", 3,
		function() return tpAutogunAtivo end, setTpAutogun)
	local flFaca = criarFlutuante("🔪", "assassino", 1,
		function() return MM2Novo.autoFaca end, setAutoFaca)
	local flKillAll = criarFlutuante("☠️🔪", "assassino", 2,
		function() return autoKillAllMurderAtivo end, setKillAll)
	local flAura = criarFlutuante("🗡️", "assassino", 3,
		function() return MM2Novo.killAura end, setKillAura)
		local flLobby = criarFlutuante("🏠", "geral", 1, nil, function()
			local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
			if hrp then
				hrp.AssemblyLinearVelocity = Vector3.zero
				hrp.AssemblyAngularVelocity = Vector3.zero
				hrp.CFrame = CFrame.new(COORDENADA_LOBBY)
			end
		end)
	local flMapa = criarFlutuante("🗺️", "geral", 2, nil, function()
		local fn = getgenv().MilkTpMapa
		if fn then fn() end
	end)
	local flFarm = criarFlutuante("💰", "geral", 3,
		function() return getgenv().MilkFarm == true end,
		function(v)
			if v then
				local iniciar = getgenv().MilkFarmIniciar
				if iniciar then iniciar() end
			else
				local parar = getgenv().MilkFarmCleanup
				if parar then parar() end
			end
		end)

	local function ligarMenuTela(menuBtn, textoBase, fl)
		menuBtn.MouseButton1Click:Connect(function()
			fl.btn.Visible = not fl.btn.Visible
			visual(menuBtn, textoBase, fl.btn.Visible)
		end)
	end
	ligarMenuTela(btnTelaAimbot, "🎯 Botão na tela: Aimbot Apenas no Assassino", flAimbot)
	ligarMenuTela(btnTelaAutoKill, "🎯☠️ Botão na tela: Auto Kill Assassino", flAutoKill)
	ligarMenuTela(btnTelaAutogun, "🔫 Botão na tela: TP Autogun", flAutogun)
	ligarMenuTela(btnTelaFaca, "🔪 Botão na tela: Tacar a Faca", flFaca)
	ligarMenuTela(btnTelaKillAll, "☠️🔪 Botão na tela: Auto Kill Murder All", flKillAll)
	ligarMenuTela(btnTelaAura, "🗡️ Botão na tela: Kill Aura Murder", flAura)
	ligarMenuTela(btnTelaLobby, "Botão na tela: TP até o lobby", flLobby)
	ligarMenuTela(btnTelaMapa, "Botão na tela: TP até mapa", flMapa)
	ligarMenuTela(btnTelaFarm, "💰 Botão na tela: Auto Farm", flFarm)

	local function aplicarMoveis(grupo, v)
		moveis[grupo] = v
		for _, fl in ipairs(flutuantes) do
			if fl.grupo == grupo then
				fl.btn.Draggable = v
			end
		end
	end
	btnMoveisXerife.MouseButton1Click:Connect(function()
		aplicarMoveis("xerife", not moveis.xerife)
		visual(btnMoveisXerife, "Botões móveis (Xerife)", moveis.xerife)
	end)
	btnMoveisAssassino.MouseButton1Click:Connect(function()
		aplicarMoveis("assassino", not moveis.assassino)
		visual(btnMoveisAssassino, "Botões móveis (Assassino)", moveis.assassino)
	end)

	btnMoveisGeral.MouseButton1Click:Connect(function()
		aplicarMoveis("geral", not moveis.geral)
		visual(btnMoveisGeral, "Botões móveis (Geral)", moveis.geral)
	end)

	-- Mantém a cor dos botões na tela igual ao estado real da função (ligada = vermelho)
	task.spawn(function()
		while getgenv().MilkHubGen == GERACAO_HUB do
			task.wait(0.15)
			for _, fl in ipairs(flutuantes) do
				fl.btn.BackgroundColor3 = (fl.pegar and fl.pegar()) and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
			end
		end
	end)
end, function(erro)
	warn("[xX_Xx Hub] erro nas funções novas do assassino: " .. tostring(erro))
end)

-- ==================== SPIN (GIRAR O BONECO) - ABA JOGADOR (NOVO) ====================
-- Dentro de uma função própria para não estourar o limite de variáveis locais do script.
xpcall(function()
	local GRAUS_POR_SEGUNDO_POR_NIVEL = 10 -- nível 670 = 6700 graus/s (~18,6 voltas por segundo)
	local nivel = 0
	local autoRotateOriginal = nil

	local spinLabel = criarBtn(abaJogador, "Spin: 0", UDim2.new(0, 0, 0, 422))
	local spinMenos = criarBtn(abaJogador, "-", UDim2.new(0, 0, 0, 454), UDim2.new(0.5, -4, 0, 28))
	local spinMais = criarBtn(abaJogador, "+", UDim2.new(0.5, 4, 0, 454), UDim2.new(0.5, -4, 0, 28))

	local function atualizarTexto()
		spinLabel.Text = "Spin: " .. nivel
		spinLabel.BackgroundColor3 = nivel > 0 and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	end

	spinMais.MouseButton1Click:Connect(function()
		nivel = math.min(nivel + 10, 670)
		atualizarTexto()
	end)

	spinMenos.MouseButton1Click:Connect(function()
		nivel = math.max(nivel - 10, 0)
		atualizarTexto()
	end)

	spinLabel.MouseButton1Click:Connect(function()
		nivel = 0
		atualizarTexto()
	end)

	RunService.Heartbeat:Connect(function(dt)
		local char = p.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local h = char and char:FindFirstChildOfClass("Humanoid")

		if nivel > 0 and hrp and h and h.Health > 0 then
			if autoRotateOriginal == nil then
				autoRotateOriginal = h.AutoRotate
			end
			h.AutoRotate = false -- evita o Humanoid brigar com a rotação
			hrp.CFrame = hrp.CFrame * CFrame.Angles(0, math.rad(nivel * GRAUS_POR_SEGUNDO_POR_NIVEL * dt), 0)
		elseif autoRotateOriginal ~= nil then
			if h then h.AutoRotate = autoRotateOriginal end
			autoRotateOriginal = nil
		end
	end)
end, function(erro)
	warn("[xX_Xx Hub] erro na função Spin: " .. tostring(erro))
end)

-- ==================== FLOAT + GRAVIDADE - ABA JOGADOR (NOVO) ====================
-- Dentro de uma função própria para não estourar o limite de variáveis locais do script.
xpcall(function()
	local MAX_PLATAFORMAS = 40                    -- passa disso, apaga a mais antiga
	local TAM_PLATAFORMA = Vector3.new(12, 1, 12)
	local GRAVIDADE_MAX = 670
	local PASSO_GRAVIDADE = 10

	local floatAtivo = false
	local plataformaAtiva = nil
	local plataformas = {}
	local gravidadeOriginal = Workspace.Gravity
	local gravidade = gravidadeOriginal
	local gravidadeModificada = false

	local floatBtn = criarBtn(abaJogador, "Float: OFF", UDim2.new(0, 0, 0, 490))
	local gravLabel = criarBtn(abaJogador, "Gravidade: " .. math.floor(gravidade + 0.5) .. " (toque p/ resetar)", UDim2.new(0, 0, 0, 522))
	local gravMenos = criarBtn(abaJogador, "-", UDim2.new(0, 0, 0, 554), UDim2.new(0.5, -4, 0, 28))
	local gravMais = criarBtn(abaJogador, "+", UDim2.new(0.5, 4, 0, 554), UDim2.new(0.5, -4, 0, 28))

	-- ===== FLOAT =====
	local function limparPlataformas()
		for _, parte in ipairs(plataformas) do
			pcall(function() parte:Destroy() end)
		end
		plataformas = {}
		plataformaAtiva = nil
	end

	-- Cria a plataforma invisível embaixo dos pés (só existe no seu cliente)
	local function criarPlataforma()
		local char = p.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local h = char and char:FindFirstChildOfClass("Humanoid")
		if not hrp or not h then return end

		local alturaPes
		if h.RigType == Enum.HumanoidRigType.R6 then
			alturaPes = 3
		else
			alturaPes = h.HipHeight + hrp.Size.Y / 2
		end

		local y = hrp.Position.Y - alturaPes - TAM_PLATAFORMA.Y / 2
		local parte = Instance.new("Part")
		parte.Name = "FloatPlat"
		parte.Size = TAM_PLATAFORMA
		parte.Anchored = true
		parte.CanCollide = true
		parte.CastShadow = false
		parte.Transparency = 1
		parte.CFrame = CFrame.new(hrp.Position.X, y, hrp.Position.Z)
		parte.Parent = Workspace

		table.insert(plataformas, parte)
		plataformaAtiva = parte
		if #plataformas > MAX_PLATAFORMAS then
			local velha = table.remove(plataformas, 1)
			pcall(function() velha:Destroy() end)
		end
	end

	-- A cada pulo: espera subir, espera chegar no topo e cria a plataforma ali.
	-- Aí você cai em cima dela, pula de novo e cria a próxima mais alta.
	UIS.JumpRequest:Connect(function()
		if not floatAtivo then return end
		task.spawn(function()
			local char = p.Character
			local hrp = char and char:FindFirstChild("HumanoidRootPart")
			if not hrp then return end

			local inicio = tick()
			local subiu = false
			while floatAtivo and tick() - inicio < 1.5 do
				if not hrp.Parent then return end
				local vy = hrp.AssemblyLinearVelocity.Y
				if not subiu then
					if vy > 5 then
						subiu = true
					elseif tick() - inicio > 0.3 then
						return -- o pulo não aconteceu
					end
				elseif vy <= 0 then
					criarPlataforma()
					return
				end
				RunService.Heartbeat:Wait()
			end
		end)
	end)

	floatBtn.MouseButton1Click:Connect(function()
		floatAtivo = not floatAtivo
		floatBtn.Text = floatAtivo and "Float: ON" or "Float: OFF"
		floatBtn.BackgroundColor3 = floatAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
		if not floatAtivo then
			limparPlataformas()
		end
	end)

	-- A plataforma mais recente acompanha você enquanto estiver em cima dela (andar não faz cair)
	RunService.Stepped:Connect(function()
		if not floatAtivo or not plataformaAtiva or not plataformaAtiva.Parent then return end
		local char = p.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local h = char and char:FindFirstChildOfClass("Humanoid")
		if not hrp or not h then return end

		local alturaPes
		if h.RigType == Enum.HumanoidRigType.R6 then
			alturaPes = 3
		else
			alturaPes = h.HipHeight + hrp.Size.Y / 2
		end

		local pesY = hrp.Position.Y - alturaPes
		local topo = plataformaAtiva.Position.Y + TAM_PLATAFORMA.Y / 2
		local diff = pesY - topo
		if diff > -1.5 and diff < 5 then
			plataformaAtiva.CFrame = CFrame.new(hrp.Position.X, plataformaAtiva.Position.Y, hrp.Position.Z)
		end
	end)

	p.CharacterAdded:Connect(limparPlataformas)

	-- ===== GRAVIDADE =====
	local function atualizarGravTexto()
		if gravidadeModificada then
			gravLabel.Text = "Gravidade: " .. math.floor(gravidade + 0.5) .. " (toque p/ resetar)"
			gravLabel.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
		else
			gravLabel.Text = "Gravidade: " .. math.floor(gravidadeOriginal + 0.5) .. " (toque p/ resetar)"
			gravLabel.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
		end
	end

	gravMais.MouseButton1Click:Connect(function()
		gravidade = math.min(gravidade + PASSO_GRAVIDADE, GRAVIDADE_MAX)
		gravidadeModificada = true
		pcall(function() Workspace.Gravity = gravidade end)
		atualizarGravTexto()
	end)

	gravMenos.MouseButton1Click:Connect(function()
		gravidade = math.max(gravidade - PASSO_GRAVIDADE, 0)
		gravidadeModificada = true
		pcall(function() Workspace.Gravity = gravidade end)
		atualizarGravTexto()
	end)

	-- tocar no texto volta pra gravidade original do jogo
	gravLabel.MouseButton1Click:Connect(function()
		gravidade = gravidadeOriginal
		gravidadeModificada = false
		pcall(function() Workspace.Gravity = gravidadeOriginal end)
		atualizarGravTexto()
	end)

	-- alguns jogos resetam a gravidade: isso mantém o valor que você escolheu
	RunService.Heartbeat:Connect(function()
		if gravidadeModificada and Workspace.Gravity ~= gravidade then
			pcall(function() Workspace.Gravity = gravidade end)
		end
	end)
end, function(erro)
	warn("[xX_Xx Hub] erro em Float/Gravidade: " .. tostring(erro))
end)

-- ==================== ROBLOX EGOR + FAKE LAG + FLOAT FAKE - ABA JOGADOR ====================
xpcall(function()
	-- Fake Lag: anda um instante, CONGELA o boneco e depois teleporta pra frente
	local T_ANDANDO = 0.05        -- segundos andando normal entre um congelamento e outro
	local T_CONGELA_ANDAR = 0.35  -- segundos congelado antes de teleportar pra frente
	local PASSO_TP = 4            -- studs que teleporta pra frente (sobe/desce pra ajustar a distância)
	-- Pular travado: ao pular, congela o boneco no ar e teleporta pra cima
	local T_CONGELA_PULO = 0.5     -- segundos congelado no ar
	local ALTURA_TP = 6           -- studs que teleporta pra cima

	-- Float Fake: flutua em câmera lenta, girando na diagonal, SUBINDO na direção que a câmera olha
	local FAKE_GRAUS_SEG = 90                    -- 90 graus/s = uma volta a cada 4s
	local FAKE_VEL_FRENTE = 6                    -- studs/s pra frente (direção da câmera)
	local FAKE_VEL_CIMA = 4                      -- studs/s subindo (nunca desce)
	local FAKE_EIXO = Vector3.new(1, 0, 1).Unit  -- eixo diagonal: meio mortal + rolamento ao mesmo tempo

	local egorBtn = criarBtn(abaJogador, "Roblox Egor: OFF", UDim2.new(0, 0, 0, 590))
	local fakeLagBtn = criarBtn(abaJogador, "Fake Lag: OFF", UDim2.new(0, 0, 0, 625))
	local floatFakeBtn = criarBtn(abaJogador, "Float Fake: OFF", UDim2.new(0, 0, 0, 660))

	-- ===== ROBLOX EGOR =====
	-- É o que o script do ScriptBlox faz, agora dentro do hub (sem carregar nada de fora):
	-- WalkSpeed 3 + animação de corrida (913376220) a 6x enquanto você se mexe.
	local EGOR_ANIM = "rbxassetid://913376220"
	local EGOR_VEL_ANIM = 6
	local EGOR_WALKSPEED = 3

	local egorAtivo = false
	local egorTrack = nil
	local egorHum = nil -- humanoid dono da animação atual

	local function pararEgorAnim()
		if egorTrack then
			pcall(function() egorTrack:Stop() end)
			pcall(function() egorTrack:Destroy() end)
		end
		egorTrack = nil
		egorHum = nil
	end

	local function prepararEgorAnim(h)
		pararEgorAnim()
		local animator = h:FindFirstChildWhichIsA("Animator")
		if not animator then
			animator = Instance.new("Animator")
			animator.Parent = h
		end
		local anim = Instance.new("Animation")
		anim.AnimationId = EGOR_ANIM
		local ok, track = pcall(function() return animator:LoadAnimation(anim) end)
		if ok and track then
			track.Priority = Enum.AnimationPriority.Movement
			egorTrack = track
			egorHum = h
		end
	end

	local function atualizarEgorBtn()
		egorBtn.Text = egorAtivo and "Roblox Egor: ON" or "Roblox Egor: OFF"
		egorBtn.BackgroundColor3 = egorAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	end

	egorBtn.MouseButton1Click:Connect(function()
		egorAtivo = not egorAtivo
		if not egorAtivo then
			pararEgorAnim()
			local char = p.Character
			local h = char and char:FindFirstChildOfClass("Humanoid")
			if h then h.WalkSpeed = 16 end
		end
		atualizarEgorBtn()
	end)

	local conexaoEgor
	conexaoEgor = RunService.RenderStepped:Connect(function()
		if getgenv().MilkHubGen ~= GERACAO_HUB or not gui.Parent then
			conexaoEgor:Disconnect()
			pararEgorAnim()
			return
		end
		if not egorAtivo then return end

		local char = p.Character
		local h = char and char:FindFirstChildOfClass("Humanoid")
		if not h or h.Health <= 0 then return end

		-- boneco novo (respawn): refaz a animação nele
		if egorHum ~= h then prepararEgorAnim(h) end

		-- se você mexeu no Speed do hub (acima de 16), o seu valor manda
		if ws <= 16 and h.WalkSpeed ~= EGOR_WALKSPEED then
			h.WalkSpeed = EGOR_WALKSPEED
		end

		if egorTrack then
			if h.MoveDirection.Magnitude == 0 then
				if egorTrack.IsPlaying then egorTrack:Stop() end
			elseif not egorTrack.IsPlaying then
				egorTrack:Play()
				egorTrack:AdjustSpeed(EGOR_VEL_ANIM)
			end
		end
	end)

	-- ===== FAKE LAG =====
	local fakeLagAtivo = false
	local estadoLag = "livre" -- "livre", "andar" (congelado andando) ou "pulo" (congelado no ar)
	local tempoLag = 0
	local congelado = false
	local puloUsado = false   -- já congelou neste pulo (rearma ao pousar)
	local dirTP = Vector3.new(0, 0, -1)

	-- congela = ancora a raiz do boneco (a animação continua, ele só não sai do lugar)
	local function congelar(v)
		congelado = v
		local char = p.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		if hrp then pcall(function() hrp.Anchored = v end) end
	end

	local function resetarFakeLag()
		if congelado then congelar(false) end
		estadoLag = "livre"
		tempoLag = 0
		puloUsado = false
	end

	fakeLagBtn.MouseButton1Click:Connect(function()
		fakeLagAtivo = not fakeLagAtivo
		resetarFakeLag()
		fakeLagBtn.Text = fakeLagAtivo and "Fake Lag: ON" or "Fake Lag: OFF"
		fakeLagBtn.BackgroundColor3 = fakeLagAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	end)

	local conexaoFakeLag
	conexaoFakeLag = RunService.Heartbeat:Connect(function(dt)
		if getgenv().MilkHubGen ~= GERACAO_HUB or not gui.Parent then
			conexaoFakeLag:Disconnect()
			if congelado then congelar(false) end
			return
		end
		if not fakeLagAtivo then return end

		local char = p.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local h = char and char:FindFirstChildOfClass("Humanoid")
		if not hrp or not h or h.Health <= 0 then
			if congelado then resetarFakeLag() end -- morreu congelado: solta o boneco
			return
		end

		local noAr = h.FloorMaterial == Enum.Material.Air
		if not noAr then puloUsado = false end

		if estadoLag == "livre" then
			tempoLag += dt
			if noAr and not puloUsado and h:GetState() == Enum.HumanoidStateType.Jumping then
				puloUsado = true
				estadoLag = "pulo"
				tempoLag = 0
				congelar(true)
			elseif not noAr and h.MoveDirection.Magnitude > 0 and tempoLag >= T_ANDANDO then
				estadoLag = "andar"
				tempoLag = 0
				dirTP = h.MoveDirection.Unit
				congelar(true)
			end
		elseif estadoLag == "andar" then
			tempoLag += dt
			if h.MoveDirection.Magnitude > 0 then dirTP = h.MoveDirection.Unit end
			if tempoLag >= T_CONGELA_ANDAR then
				congelar(false)
				hrp.CFrame = hrp.CFrame + dirTP * PASSO_TP
				estadoLag = "livre"
				tempoLag = 0
			end
		else -- "pulo"
			tempoLag += dt
			if tempoLag >= T_CONGELA_PULO then
				congelar(false)
				hrp.CFrame = hrp.CFrame + Vector3.new(0, ALTURA_TP, 0)
				hrp.AssemblyLinearVelocity = Vector3.zero
				estadoLag = "livre"
				tempoLag = 0
			end
		end
	end)

	-- ===== FLOAT FAKE: câmera lenta, gira na diagonal, sobe na direção que você olha =====
	local floatFakeAtivo = false
	local autoRotateFake = nil

	local function atualizarBotaoFloatFake()
		floatFakeBtn.Text = floatFakeAtivo and "Float Fake: ON" or "Float Fake: OFF"
		floatFakeBtn.BackgroundColor3 = floatFakeAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	end

	local function desligarFloatFake()
		if not floatFakeAtivo then return end
		floatFakeAtivo = false
		local char = p.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local h = char and char:FindFirstChildOfClass("Humanoid")
		if hrp then
			hrp.AssemblyLinearVelocity = Vector3.zero
			hrp.AssemblyAngularVelocity = Vector3.zero
			-- volta de pé, olhando pra onde estava virado (só o giro horizontal)
			local olhar = hrp.CFrame.LookVector
			local plano = Vector3.new(olhar.X, 0, olhar.Z)
			if plano.Magnitude < 0.05 then
				local cam = Workspace.CurrentCamera
				local c = cam and cam.CFrame.LookVector or Vector3.new(0, 0, -1)
				plano = Vector3.new(c.X, 0, c.Z)
			end
			if plano.Magnitude > 0.01 then
				hrp.CFrame = CFrame.lookAt(hrp.Position, hrp.Position + plano.Unit)
			end
		end
		if h then
			h.PlatformStand = false
			if autoRotateFake ~= nil then h.AutoRotate = autoRotateFake end
			pcall(function() h:ChangeState(Enum.HumanoidStateType.GettingUp) end)
		end
		autoRotateFake = nil
		atualizarBotaoFloatFake()
	end

	floatFakeBtn.MouseButton1Click:Connect(function()
		if floatFakeAtivo then
			desligarFloatFake()
		else
			floatFakeAtivo = true
			atualizarBotaoFloatFake()
		end
	end)

	local conexaoFloatFake
	conexaoFloatFake = RunService.Heartbeat:Connect(function(dt)
		if getgenv().MilkHubGen ~= GERACAO_HUB or not gui.Parent then
			conexaoFloatFake:Disconnect()
			return
		end
		if not floatFakeAtivo then return end

		local char = p.Character
		local hrp = char and char:FindFirstChild("HumanoidRootPart")
		local h = char and char:FindFirstChildOfClass("Humanoid")
		if not hrp or not h or h.Health <= 0 then return end

		if autoRotateFake == nil then
			autoRotateFake = h.AutoRotate
		end
		h.AutoRotate = false
		h.PlatformStand = true -- solta o equilíbrio do boneco pra ele poder girar de verdade

		-- "pra frente" = pra onde a câmera aponta (só horizontal); a subida é separada e nunca negativa
		local frente = Vector3.new(0, 0, -1)
		local cam = Workspace.CurrentCamera
		if cam then
			local l = cam.CFrame.LookVector
			local plano = Vector3.new(l.X, 0, l.Z)
			if plano.Magnitude > 0.01 then frente = plano.Unit end
		end
		local deriva = frente * FAKE_VEL_FRENTE + Vector3.new(0, FAKE_VEL_CIMA, 0)

		-- avança devagar, sobe e gira em volta do eixo diagonal; sem gravidade
		hrp.CFrame = (hrp.CFrame + deriva * dt)
			* CFrame.fromAxisAngle(FAKE_EIXO, math.rad(FAKE_GRAUS_SEG * dt))
		hrp.AssemblyLinearVelocity = Vector3.zero
		hrp.AssemblyAngularVelocity = Vector3.zero
	end)

	p.CharacterAdded:Connect(function()
		resetarFakeLag()
		autoRotateFake = nil
		if floatFakeAtivo then
			floatFakeAtivo = false
			atualizarBotaoFloatFake()
		end
	end)
end, function(erro)
	warn("[xX_Xx Hub] erro em Egor/Fake Lag/Float Fake: " .. tostring(erro))
end)

-- ==================== ESP LINE POR PAPEL - ABA MM2 (NOVO) ====================
xpcall(function()
	local ativo = false
	local emBaixo = true
	local escondido = true
	local CORES = {
		Murderer = Color3.fromRGB(255, 0, 0),
		Sheriff = Color3.fromRGB(0, 120, 255),
		Innocent = Color3.fromRGB(0, 255, 0),
	}

	local espLineMm2Btn = criarBtn(abaMm2, "ESP LINE: OFF", UDim2.new(0, 0, 0, 35))
	local ladoBtn = criarBtn(abaMm2, "Linha: Em baixo", UDim2.new(0, 0, 0, 70))

	local function esconderTudo()
		for _, linha in pairs(mm2TracerLines) do
			linha.Visible = false
		end
		escondido = true
	end

	espLineMm2Btn.MouseButton1Click:Connect(function()
		ativo = not ativo
		espLineMm2Btn.Text = ativo and "ESP LINE: ON" or "ESP LINE: OFF"
		espLineMm2Btn.BackgroundColor3 = ativo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
		if not ativo then esconderTudo() end
	end)

	ladoBtn.MouseButton1Click:Connect(function()
		emBaixo = not emBaixo
		ladoBtn.Text = emBaixo and "Linha: Em baixo" or "Linha: Em cima"
	end)

	Pessoas.PlayerRemoving:Connect(function(plr)
		local linha = mm2TracerLines[plr]
		if linha then
			pcall(function() linha:Remove() end)
			mm2TracerLines[plr] = nil
		end
	end)

	RunService.RenderStepped:Connect(function()
		if not ativo then
			if not escondido then esconderTudo() end
			return
		end
		escondido = false

		local cam = Workspace.CurrentCamera
		if not cam then return end
		local vp = cam.ViewportSize
		-- a linha sai alinhada com o personagem: mesmo X dele na tela (embaixo = borda de baixo, em cima = borda de cima)
		local xOrigem = vp.X / 2
		local meuHrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if meuHrp then
			local meuPonto, meuNaTela = cam:WorldToViewportPoint(meuHrp.Position)
			if meuNaTela and meuPonto.Z > 0 then xOrigem = meuPonto.X end
		end
		local origem = Vector2.new(xOrigem, emBaixo and vp.Y or 0)

		for _, plr in ipairs(Pessoas:GetPlayers()) do
			if plr ~= p then
				local char = plr.Character
				local alvo = char and char:FindFirstChild("HumanoidRootPart")
				local h = char and char:FindFirstChildOfClass("Humanoid")
				local linha = mm2TracerLines[plr]

				if alvo and h and h.Health > 0 then
					if not linha then
						linha = getgenv().MilkNovaLinha()
						linha.Thickness = 1.5
						linha.Transparency = 1
						mm2TracerLines[plr] = linha
					end
					local pos, naTela = cam:WorldToViewportPoint(alvo.Position)
					if naTela then
						linha.Color = CORES[detectarPapelMM2(plr)] or Color3.fromRGB(255, 255, 255)
						linha.From = origem
						linha.To = Vector2.new(pos.X, pos.Y)
						linha.Visible = true
					else
						linha.Visible = false
					end
				elseif linha then
					linha.Visible = false
				end
			end
		end
	end)
end, function(erro)
	warn("[xX_Xx Hub] erro no ESP LINE: " .. tostring(erro))
end)

-- ==================== CHAMS MM2 & LOOP ====================
RunService.RenderStepped:Connect(function()
	if mm2EspArmaAtivo then
		atualizarEspArma()
	end
	
	for _, plr in pairs(Pessoas:GetPlayers()) do
		if plr ~= p and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
			local papel = detectarPapelMM2(plr)
			local deveMostrar = false
			local corPapel = Color3.fromRGB(255, 255, 255)
			local textoPapel = ""
			
			if papel == "Murderer" and mm2AssassinoAtivo then
				deveMostrar = true
				corPapel = Color3.fromRGB(255, 0, 0)
				textoPapel = "[ASSASSINO] " .. plr.Name
			elseif papel == "Sheriff" and mm2XerifeAtivo then
				deveMostrar = true
				corPapel = Color3.fromRGB(0, 120, 255)
				textoPapel = "[XERIFE/HERÓI] " .. plr.Name
			elseif papel == "Innocent" and mm2InocenteAtivo then
				deveMostrar = true
				corPapel = Color3.fromRGB(0, 255, 0)
				textoPapel = "[INOCENTE] " .. plr.Name
			end
			
			if deveMostrar then
				local box = mm2Boxes[plr]
				if not box or box.Parent ~= plr.Character then
					if box then box:Destroy() end
					box = Instance.new("Highlight")
					box.Adornee = plr.Character
					box.FillTransparency = 0.4
					box.OutlineTransparency = 0
					box.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
					box.Parent = plr.Character
					mm2Boxes[plr] = box
				end
				box.FillColor = corPapel
				box.OutlineColor = Color3.fromRGB(255, 255, 255)
				
				local tag = mm2Tags[plr]
				local head = plr.Character:FindFirstChild("Head")
				if head and (not tag or tag.Parent ~= head) then
					if tag then tag:Destroy() end
					tag = Instance.new("BillboardGui")
					tag.Size = UDim2.new(0, 160, 0, 40)
					tag.StudsOffset = Vector3.new(0, 2.5, 0)
					tag.AlwaysOnTop = true
					tag.Adornee = head
					
					local txt = Instance.new("TextLabel", tag)
					txt.Size = UDim2.new(1, 0, 1, 0)
					txt.BackgroundTransparency = 1
					txt.TextColor3 = Color3.fromRGB(255, 255, 255)
					txt.TextStrokeTransparency = 0
					txt.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
					txt.Font = Enum.Font.Code
					txt.TextSize = 13
					txt.Name = "LabelPapel"
					tag.Parent = head
					mm2Tags[plr] = tag
				end
				if tag and tag:FindFirstChild("LabelPapel") then
					tag.LabelPapel.Text = textoPapel
					tag.LabelPapel.TextColor3 = corPapel
				end
			else
				if mm2Boxes[plr] then mm2Boxes[plr]:Destroy() mm2Boxes[plr] = nil end
				if mm2Tags[plr] then mm2Tags[plr]:Destroy() mm2Tags[plr] = nil end
			end
		else
			if mm2Boxes[plr] then mm2Boxes[plr]:Destroy() mm2Boxes[plr] = nil end
			if mm2Tags[plr] then mm2Tags[plr]:Destroy() mm2Tags[plr] = nil end
		end
	end
end)

-- ==================== ABA CONFIGURAR ====================
local lblKeybind = Instance.new("TextLabel", abaConfig)
lblKeybind.Size = UDim2.new(1, 0, 0, 20)
lblKeybind.Position = UDim2.new(0, 0, 0, 0)
lblKeybind.Text = "Atalho Teclado: NENHUM"
lblKeybind.Font = Enum.Font.Code
lblKeybind.TextSize = 12
lblKeybind.TextColor3 = Color3.fromRGB(255, 255, 0)
lblKeybind.BackgroundTransparency = 1
lblKeybind.ZIndex = 5

local btnDefinirKeybind = criarBtn(abaConfig, "Clique para definir Tecla", UDim2.new(0, 0, 0, 22))
btnDefinirKeybind.MouseButton1Click:Connect(function()
	aguardandoTecla = true
	btnDefinirKeybind.Text = "Pressione uma tecla..."
	btnDefinirKeybind.BackgroundColor3 = Color3.fromRGB(180, 180, 0)
end)

UIS.InputBegan:Connect(function(input, gameProcessed)
	if aguardandoTecla and input.UserInputType == Enum.UserInputType.Keyboard then
		teclaAtalho = input.KeyCode
		lblKeybind.Text = "Atalho Teclado: " .. tostring(teclaAtalho.Name)
		btnDefinirKeybind.Text = "Alterar Tecla"
		btnDefinirKeybind.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
		aguardandoTecla = false
		return
	end
	if not gameProcessed and teclaAtalho and input.KeyCode == teclaAtalho then
		f.Visible = not f.Visible
	end
end)

local toggleCaveiraBtn = criarBtn(abaConfig, "Caveira Invisível: OFF", UDim2.new(0, 0, 0, 57))
toggleCaveiraBtn.MouseButton1Click:Connect(function()
	if titleButton then
		caveiraVisivelAtiva = not caveiraVisivelAtiva
		titleButton.ImageTransparency = caveiraVisivelAtiva and 0 or 1
		toggleCaveiraBtn.Text = caveiraVisivelAtiva and "Caveira Invisível: OFF" or "Caveira Invisível: ON"
		toggleCaveiraBtn.BackgroundColor3 = caveiraVisivelAtiva and Color3.fromRGB(25, 25, 25) or Color3.fromRGB(180, 0, 0)
	end
end)

local lblTemas = Instance.new("TextLabel", abaConfig)
lblTemas.Size = UDim2.new(1, 0, 0, 20)
lblTemas.Position = UDim2.new(0, 0, 0, 93)
lblTemas.Text = "--- ESTILOS DE TEMA ---"
lblTemas.Font = Enum.Font.Code
lblTemas.TextSize = 12
lblTemas.TextColor3 = Color3.fromRGB(255, 255, 255)
lblTemas.BackgroundTransparency = 1
lblTemas.ZIndex = 5

local btnTemaHacker = criarBtn(abaConfig, "💻 Tema Hacker", UDim2.new(0, 0, 0, 118))
local btnTemaMinecraft = criarBtn(abaConfig, "⛏️ Tema Minecraft", UDim2.new(0, 0, 0, 153))
local btnTemaTubers = criarBtn(abaConfig, "👺 Tema Tubers93", UDim2.new(0, 0, 0, 188))
local btnTemaCachorro = criarBtn(abaConfig, "🐶 Tema Cachorro (só proprietário)", UDim2.new(0, 0, 0, 223))
local btnTemaHST = criarBtn(abaConfig, "💀 Tema HST", UDim2.new(0, 0, 0, 258))
local btnTemaPadrao = criarBtn(abaConfig, "🔄 Tema Padrão (RGB)", UDim2.new(0, 0, 0, 293))

btnTemaHacker.MouseButton1Click:Connect(function() aplicarTema("hacker") end)
btnTemaMinecraft.MouseButton1Click:Connect(function() aplicarTema("minecraft") end)
btnTemaTubers.MouseButton1Click:Connect(function() aplicarTema("tubers93") end)
btnTemaPadrao.MouseButton1Click:Connect(function() aplicarTema("padrao") end)
btnTemaCachorro.MouseButton1Click:Connect(function() aplicarTema("cachorro") end)
btnTemaHST.MouseButton1Click:Connect(function() aplicarTema("hst") end)

local corPainelBtn = criarBtn(abaConfig, "Cor do Painel: RGB 🌈", UDim2.new(0, 0, 0, 333))
local subMenuCores = Instance.new("Frame", abaConfig)
subMenuCores.Size = UDim2.new(1, 0, 0, 190)
subMenuCores.Position = UDim2.new(0, 0, 0, 365)
subMenuCores.BackgroundTransparency = 1
subMenuCores.Visible = false
subMenuCores.ZIndex = 5

local function criarSubCorBtn(txt, yPos, corDestino, isRgb)
	local b = Instance.new("TextButton", subMenuCores)
	b.Size = UDim2.new(1, 0, 0, 28)
	b.Position = UDim2.new(0, 0, 0, yPos)
	b.Text = txt
	b.Font = Enum.Font.Code
	b.TextSize = 11
	b.TextColor3 = Color3.fromRGB(255, 255, 255)
	b.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	b.BorderSizePixel = 0
	b.ZIndex = 6
	addCorner(b, 6)
	table.insert(todosBotoes, b)
	
	b.MouseButton1Click:Connect(function()
		if isRgb then
			painelRgbAtivo = true
			corPainelBtn.Text = "Cor do Painel: RGB 🌈"
		else
			painelRgbAtivo = false
			corPainelAtual = corDestino
			corPainelBtn.Text = "Cor do Painel: " .. txt
		end
		subMenuCores.Visible = false
	end)
	return b
end

criarSubCorBtn("🔴 Vermelho", 0, Color3.fromRGB(255, 0, 0), false)
criarSubCorBtn("🟠 Laranja", 32, Color3.fromRGB(255, 128, 0), false)
criarSubCorBtn("🟡 Amarelo", 64, Color3.fromRGB(255, 255, 0), false)
criarSubCorBtn("🟢 Verde", 96, Color3.fromRGB(0, 255, 0), false)
criarSubCorBtn("🔵 Azul", 128, Color3.fromRGB(0, 128, 255), false)
criarSubCorBtn("🌈 RGB", 160, nil, true)

corPainelBtn.MouseButton1Click:Connect(function()
	subMenuCores.Visible = not subMenuCores.Visible
end)

-- ==================== ABA JOGADOR ====================
local speedLabel = criarBtn(abaJogador, "Speed: 16", UDim2.new(0, 0, 0, 0))
local speedMenos = criarBtn(abaJogador, "-", UDim2.new(0, 0, 0, 32), UDim2.new(0.5, -4, 0, 28))
local speedMais = criarBtn(abaJogador, "+", UDim2.new(0.5, 4, 0, 32), UDim2.new(0.5, -4, 0, 28))

local jumpLabel = criarBtn(abaJogador, "Jump: 50", UDim2.new(0, 0, 0, 65))
local jumpMenos = criarBtn(abaJogador, "-", UDim2.new(0, 0, 0, 97), UDim2.new(0.5, -4, 0, 28))
local jumpMais = criarBtn(abaJogador, "+", UDim2.new(0.5, 4, 0, 97), UDim2.new(0.5, -4, 0, 28))

local hitboxLabel = criarBtn(abaJogador, "Hitbox Size: 2", UDim2.new(0, 0, 0, 130))
local hitboxMenos = criarBtn(abaJogador, "-", UDim2.new(0, 0, 0, 162), UDim2.new(0.5, -4, 0, 28))
local hitboxMais = criarBtn(abaJogador, "+", UDim2.new(0.5, 4, 0, 162), UDim2.new(0.5, -4, 0, 28))

local noclipBtn = criarBtn(abaJogador, "Noclip: OFF", UDim2.new(0, 0, 0, 195))
local flyBtn = criarBtn(abaJogador, "Fly: OFF", UDim2.new(0, 0, 0, 227))
local invisivelBtn = criarBtn(abaJogador, "Invisível: OFF", UDim2.new(0, 0, 0, 259))
local espBtn = criarBtn(abaJogador, "ESP Box + @: OFF", UDim2.new(0, 0, 0, 291))
local espLineBtn = criarBtn(abaJogador, "ESP Line Players: OFF", UDim2.new(0, 0, 0, 323))
local aimbotBtn = criarBtn(abaJogador, "Aimbot: OFF", UDim2.new(0, 0, 0, 355))
local aimbotParteBtn = criarBtn(abaJogador, "Alvo Aimbot: Cabeça", UDim2.new(0, 0, 0, 387))

-- ==================== ABA PESSOAS & MINI PAINEL ====================
local containerLista = Instance.new("ScrollingFrame", abaLista)
containerLista.Size = UDim2.new(1, 0, 1, 0)
containerLista.BackgroundTransparency = 1
containerLista.ScrollBarThickness = 4
containerLista.CanvasSize = UDim2.new(0, 0, 0, 0)
containerLista.ZIndex = 5

local miniPainel = Instance.new("Frame", gui)
miniPainel.Size = UDim2.new(0, 190, 0, 125)
miniPainel.Position = UDim2.new(0.5, -95, 0.5, -62)
miniPainel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
miniPainel.BorderSizePixel = 0
miniPainel.Visible = false
miniPainel.Active = true
miniPainel.Draggable = true
miniPainel.ZIndex = 15
addCorner(miniPainel, 8)

local miniStroke = Instance.new("UIStroke", miniPainel)
miniStroke.Color = Color3.fromRGB(255, 0, 0)
miniStroke.Thickness = 2

local miniLabel = Instance.new("TextLabel", miniPainel)
miniLabel.Size = UDim2.new(1, 0, 0, 22)
miniLabel.Position = UDim2.new(0, 0, 0, 4)
miniLabel.Text = "Alvo: Nenhum"
miniLabel.Font = Enum.Font.Code
miniLabel.TextSize = 11
miniLabel.TextColor3 = Color3.fromRGB(255, 255, 0)
miniLabel.BackgroundTransparency = 1
miniLabel.ZIndex = 16

local tpMiniBtn = Instance.new("TextButton", miniPainel)
tpMiniBtn.Size = UDim2.new(0.28, 0, 0, 28)
tpMiniBtn.Position = UDim2.new(0.03, 0, 0, 28)
tpMiniBtn.Text = "TP"
tpMiniBtn.Font = Enum.Font.Code
tpMiniBtn.TextSize = 11
tpMiniBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
tpMiniBtn.BackgroundColor3 = Color3.fromRGB(120, 0, 0)
tpMiniBtn.BorderSizePixel = 0
tpMiniBtn.ZIndex = 16
addCorner(tpMiniBtn, 5)

local viewMiniBtn = Instance.new("TextButton", miniPainel)
viewMiniBtn.Size = UDim2.new(0.31, 0, 0, 28)
viewMiniBtn.Position = UDim2.new(0.34, 0, 0, 28)
viewMiniBtn.Text = "View: OFF"
viewMiniBtn.Font = Enum.Font.Code
viewMiniBtn.TextSize = 10
viewMiniBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
viewMiniBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
viewMiniBtn.BorderSizePixel = 0
viewMiniBtn.ZIndex = 16
addCorner(viewMiniBtn, 5)

local flingMiniBtn = Instance.new("TextButton", miniPainel)
flingMiniBtn.Size = UDim2.new(0.29, 0, 0, 28)
flingMiniBtn.Position = UDim2.new(0.68, 0, 0, 28)
flingMiniBtn.Text = "Fling"
flingMiniBtn.Font = Enum.Font.Code
flingMiniBtn.TextSize = 10
flingMiniBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
flingMiniBtn.BackgroundColor3 = Color3.fromRGB(150, 0, 0)
flingMiniBtn.BorderSizePixel = 0
flingMiniBtn.ZIndex = 16
addCorner(flingMiniBtn, 5)

local fecharMini = Instance.new("TextButton", miniPainel)
fecharMini.Size = UDim2.new(0.94, 0, 0, 24)
fecharMini.Position = UDim2.new(0.03, 0, 0, 68)
fecharMini.Text = "Fechar"
fecharMini.Font = Enum.Font.Code
fecharMini.TextSize = 10
fecharMini.TextColor3 = Color3.fromRGB(200, 150, 150)
fecharMini.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
fecharMini.BorderSizePixel = 0
fecharMini.ZIndex = 16
addCorner(fecharMini, 5)

fecharMini.MouseButton1Click:Connect(function()
	miniPainel.Visible = false
	espectandoAtivo = false
	viewMiniBtn.Text = "View: OFF"
	viewMiniBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	Camera.CameraType = Enum.CameraType.Custom
	if p.Character and p.Character:FindFirstChildOfClass("Humanoid") then
		Camera.CameraSubject = p.Character:FindFirstChildOfClass("Humanoid")
	end
	jogadorSelecionado = nil
end)

tpMiniBtn.MouseButton1Click:Connect(function()
	if jogadorSelecionado and jogadorSelecionado.Character and jogadorSelecionado.Character:FindFirstChild("HumanoidRootPart") then
		local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if hrp then
			hrp.CFrame = jogadorSelecionado.Character.HumanoidRootPart.CFrame + Vector3.new(0, 3, 0)
		end
	end
end)

flingMiniBtn.MouseButton1Click:Connect(function()
	if jogadorSelecionado then
		FlingNoAlvo(jogadorSelecionado)
	end
end)

viewMiniBtn.MouseButton1Click:Connect(function()
	espectandoAtivo = not espectandoAtivo
	viewMiniBtn.Text = espectandoAtivo and "View: ON" or "View: OFF"
	viewMiniBtn.BackgroundColor3 = espectandoAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if espectandoAtivo and jogadorSelecionado and jogadorSelecionado.Character then
		local humanoid = jogadorSelecionado.Character:FindFirstChildOfClass("Humanoid")
		if humanoid then
			Camera.CameraType = Enum.CameraType.Custom
			Camera.CameraSubject = humanoid
		end
	else
		Camera.CameraType = Enum.CameraType.Custom
		if p.Character and p.Character:FindFirstChildOfClass("Humanoid") then
			Camera.CameraSubject = p.Character:FindFirstChildOfClass("Humanoid")
		end
	end
end)

local function atualizarListaPessoas()
	for _, v in pairs(containerLista:GetChildren()) do
		if v:IsA("TextButton") then v:Destroy() end
	end
	local y = 0
	for _, plr in pairs(Pessoas:GetPlayers()) do
		if plr ~= p then
			local btn = Instance.new("TextButton", containerLista)
			btn.Size = UDim2.new(1, 0, 0, 28)
			btn.Position = UDim2.new(0, 0, 0, y)
			btn.Text = plr.Name
			btn.Font = Enum.Font.Code
			btn.TextSize = 11
			btn.TextColor3 = Color3.fromRGB(255, 255, 255)
			btn.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
			btn.BorderSizePixel = 0
			btn.ZIndex = 6
			addCorner(btn, 6)
			
			btn.MouseButton1Click:Connect(function()
				jogadorSelecionado = plr
				miniLabel.Text = "Alvo: " .. plr.Name
				miniPainel.Visible = true
			end)
			y = y + 32
		end
	end
	containerLista.CanvasSize = UDim2.new(0, 0, 0, y)
end

Pessoas.PlayerAdded:Connect(atualizarListaPessoas)
Pessoas.PlayerRemoving:Connect(atualizarListaPessoas)
task.spawn(atualizarListaPessoas)

-- ==================== ABA SCRIPTS ====================
local infit = criarBtn(abaScripts, "Infit Jump: OFF", UDim2.new(0, 0, 0, 0))
local touchFlingBtn = criarBtn(abaScripts, "Touch Fling: OFF", UDim2.new(0, 0, 0, 32))
local rgbBonecoBtn = criarBtn(abaScripts, "RGB Boneco (RBLGBT): OFF", UDim2.new(0, 0, 0, 64))
local dropkickBtn = criarBtn(abaScripts, "DropKick: Executar", UDim2.new(0, 0, 0, 96))

local travarServeBtn = criarBtn(abaScripts, "Cuidado vc vai ser lagado☢️: OFF", UDim2.new(0, 0, 0, 128))
local transMapBtn = criarBtn(abaScripts, "Transparência: OFF", UDim2.new(0, 0, 0, 160))
local clickTpBtn = criarBtn(abaScripts, "Click TP (Tool)", UDim2.new(0, 0, 0, 192))
local seletorAlvoBtn = criarBtn(abaScripts, "Seletor (Tool)", UDim2.new(0, 0, 0, 224))
local c00lkiddThemeBtn = criarBtn(abaScripts, "c00lkidd Fake: OFF", UDim2.new(0, 0, 0, 256))

local allItensBtn = criarBtn(abaScripts, "All Itens", UDim2.new(0, 0, 0, 288))
allItensBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
allItensBtn.TextColor3 = Color3.fromRGB(255, 255, 255)

local excluir = criarBtn(abaScripts, "Excluir Painel", UDim2.new(0, 0, 0, 320))
excluir.BackgroundColor3 = Color3.fromRGB(120, 20, 20)

task.spawn(function()
	while getgenv().MilkHubGen == GERACAO_HUB do
		if painelRgbAtivo and temaAtual == "padrao" then
			local hue = tick() % 5 / 5
			local corRgb = Color3.fromHSV(hue, 1, 1)
			strokeMain.Color = corRgb
			titulo.TextColor3 = corRgb
		elseif not painelRgbAtivo and temaAtual == "padrao" then
			strokeMain.Color = corPainelAtual
			titulo.TextColor3 = corPainelAtual
		end
		task.wait()
	end
end)

local function hum()
	return p.Character and p.Character:FindFirstChildOfClass("Humanoid")
end

fechar.MouseButton1Click:Connect(function()
	f.Visible = false
end)

local function aplicarHitboxDireta()
	for _, otherPlayer in pairs(Pessoas:GetPlayers()) do
		if otherPlayer ~= p and otherPlayer.Character then
			local hrp = otherPlayer.Character:FindFirstChild("HumanoidRootPart")
			local h = otherPlayer.Character:FindFirstChildOfClass("Humanoid")
			if hrp and h and h.Health > 0 then
				if not tamanhosOriginaisHrps[hrp] then
					tamanhosOriginaisHrps[hrp] = hrp.Size
				end
				if hitboxSize > 2 then
					hrp.Size = Vector3.new(hitboxSize, hitboxSize, hitboxSize)
					hrp.Transparency = 0.7
					hrp.Color = Color3.fromRGB(255, 0, 0)
					hrp.Material = Enum.Material.Neon
					hrp.CanCollide = false
				else
					hrp.Size = tamanhosOriginaisHrps[hrp]
					hrp.Transparency = 1
				end
			end
		end
	end
end

hitboxMais.MouseButton1Click:Connect(function()
	hitboxSize = math.min(hitboxSize + 10, 400)
	hitboxLabel.Text = "Hitbox Size: " .. hitboxSize
	aplicarHitboxDireta()
end)

hitboxMenos.MouseButton1Click:Connect(function()
	hitboxSize = math.max(hitboxSize - 10, 2)
	hitboxLabel.Text = "Hitbox Size: " .. hitboxSize
	aplicarHitboxDireta()
end)

aimbotBtn.MouseButton1Click:Connect(function()
	aimbotAtivo = not aimbotAtivo
	aimbotBtn.Text = aimbotAtivo and "Aimbot: ON" or "Aimbot: OFF"
	aimbotBtn.BackgroundColor3 = aimbotAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if not aimbotApenasAssassinoAtivo then
		fovCircle.Visible = aimbotAtivo
	end
end)

aimbotParteBtn.MouseButton1Click:Connect(function()
	if aimbotParteAlvo == "Head" then
		aimbotParteAlvo = "Torso"
		aimbotParteBtn.Text = "Alvo Aimbot: Tronco"
	else
		aimbotParteAlvo = "Head"
		aimbotParteBtn.Text = "Alvo Aimbot: Cabeça"
	end
end)

-- ==================== FUNÇÕES DE AIMBOT CORRIGIDAS ====================
local function obterAlvoAimbotGeral()
	local melhorAlvo = nil
	local menorDistancia = math.huge
	local meuChar = p.Character
	if not meuChar or not meuChar:FindFirstChild("HumanoidRootPart") then return nil end
	local centroTela = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
	
	for _, plr in pairs(Pessoas:GetPlayers()) do
		if plr ~= p and plr.Character then
			local h = plr.Character:FindFirstChildOfClass("Humanoid")
			if h and h.Health > 0 then
				local parteAlvoObj = nil
				if aimbotParteAlvo == "Head" then
					parteAlvoObj = plr.Character:FindFirstChild("Head")
				else
					parteAlvoObj = plr.Character:FindFirstChild("HumanoidRootPart") or plr.Character:FindFirstChild("UpperTorso") or plr.Character:FindFirstChild("Torso")
				end
				
				if parteAlvoObj then
					local screenPos, onScreen = Camera:WorldToViewportPoint(parteAlvoObj.Position)
					if onScreen then
						local distTela = (Vector2.new(screenPos.X, screenPos.Y) - centroTela).Magnitude
						if distTela <= fovCircle.Radius and distTela < menorDistancia then
							menorDistancia = distTela
							melhorAlvo = parteAlvoObj
						end
					end
				end
			end
		end
	end
	return melhorAlvo
end

local function obterAlvoAssassinoMM2()
	local melhorAlvo = nil
	local menorDistancia = math.huge
	local centroTela = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
	
	for _, plr in pairs(Pessoas:GetPlayers()) do
		if plr ~= p and plr.Character and detectarPapelMM2(plr) == "Murderer" then
			local h = plr.Character:FindFirstChildOfClass("Humanoid")
			if h and h.Health > 0 then
				local parteAlvoObj = plr.Character:FindFirstChild("HumanoidRootPart") or plr.Character:FindFirstChild("UpperTorso") or plr.Character:FindFirstChild("Torso")
				if parteAlvoObj then
					local screenPos, onScreen = Camera:WorldToViewportPoint(parteAlvoObj.Position)
					if onScreen then
						local distTela = (Vector2.new(screenPos.X, screenPos.Y) - centroTela).Magnitude
						if distTela <= fovCircle.Radius and distTela < menorDistancia then
							menorDistancia = distTela
							melhorAlvo = parteAlvoObj
						end
					end
				end
			end
		end
	end
	return melhorAlvo
end

seletorAlvoBtn.MouseButton1Click:Connect(function()
	local backpack = p:FindFirstChildOfClass("Backpack")
	if not backpack then return end
	if p.Character and p.Character:FindFirstChild("Seletor Alvo") or backpack:FindFirstChild("Seletor Alvo") then return end
	
	local tool = Instance.new("Tool")
	tool.Name = "Seletor Alvo"
	tool.RequiresHandle = false
	tool.Parent = backpack
	
	tool.Activated:Connect(function()
		local mouseTarget = Mouse.Target
		if mouseTarget and mouseTarget.Parent then
			local charEncontrado = mouseTarget.Parent
			local playerEncontrado = Pessoas:GetPlayerFromCharacter(charEncontrado)
			if not playerEncontrado and charEncontrado.Parent then
				playerEncontrado = Pessoas:GetPlayerFromCharacter(charEncontrado.Parent)
			end
			if playerEncontrado and playerEncontrado ~= p then
				jogadorSelecionado = playerEncontrado
				miniLabel.Text = "Alvo: " .. playerEncontrado.Name
				miniPainel.Visible = true
			end
		end
	end)
end)

c00lkiddThemeBtn.MouseButton1Click:Connect(function()
	c00lkiddAtivo = not c00lkiddAtivo
	c00lkiddThemeBtn.Text = c00lkiddAtivo and "c00lkidd Fake: ON" or "c00lkidd Fake: OFF"
	c00lkiddThemeBtn.BackgroundColor3 = c00lkiddAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if c00lkiddAtivo then
		pcall(function()
			local sky = Workspace:FindFirstChildOfClass("Sky") or Instance.new("Sky", Workspace)
			sky.SkyboxBk = "rbxassetid://0"
			sky.SkyboxDn = "rbxassetid://0"
			sky.SkyboxFt = "rbxassetid://0"
			sky.SkyboxLf = "rbxassetid://0"
			sky.SkyboxRt = "rbxassetid://0"
			sky.SkyboxUp = "rbxassetid://0"
			Workspace.Gravity = 50
		end)
	else
		pcall(function()
			Workspace.Gravity = 196.2
		end)
	end
end)

rgbBonecoBtn.MouseButton1Click:Connect(function()
	rgbBonecoAtivo = not rgbBonecoAtivo
	rgbBonecoBtn.Text = rgbBonecoAtivo and "RGB Boneco (RBLGBT): ON" or "RGB Boneco (RBLGBT): OFF"
	rgbBonecoBtn.BackgroundColor3 = rgbBonecoAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
end)

invisivelBtn.MouseButton1Click:Connect(function()
	invisivelAtivo = not invisivelAtivo
	invisivelBtn.Text = invisivelAtivo and "Invisível: ON" or "Invisível: OFF"
	invisivelBtn.BackgroundColor3 = invisivelAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	aplicarInvisibilidadePersonagem(invisivelAtivo)
end)

dropkickBtn.MouseButton1Click:Connect(function()
	pcall(function()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/platinww/CrustyMain/refs/heads/main/universal/DropKick.lua"))()
		dropkickBtn.Text = "DropKick: Executado!"
		task.delay(2, function()
			dropkickBtn.Text = "DropKick: Executar"
		end)
	end)
end)

speedMais.MouseButton1Click:Connect(function()
	ws = math.min(ws + 10, 200)
	speedLabel.Text = "Speed: " .. ws
end)

speedMenos.MouseButton1Click:Connect(function()
	ws = math.max(ws - 10, 16)
	speedLabel.Text = "Speed: " .. ws
end)

jumpMais.MouseButton1Click:Connect(function()
	jp = math.min(jp + 25, 400)
	jumpLabel.Text = "Jump: " .. jp
	if hum() then hum().JumpPower = jp end
end)

jumpMenos.MouseButton1Click:Connect(function()
	jp = math.max(jp - 25, 50)
	jumpLabel.Text = "Jump: " .. jp
	if hum() then hum().JumpPower = jp end
end)

noclipBtn.MouseButton1Click:Connect(function()
	noclipAtivo = not noclipAtivo
	noclipBtn.Text = noclipAtivo and "Noclip: ON" or "Noclip: OFF"
	noclipBtn.BackgroundColor3 = noclipAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
end)

flyBtn.MouseButton1Click:Connect(function()
	flyAtivo = not flyAtivo
	flyBtn.Text = flyAtivo and "Fly: ON" or "Fly: OFF"
	flyBtn.BackgroundColor3 = flyAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if flyAtivo then
		pcall(function()
			loadstring(game:HttpGet("https://pastebin.com/raw/TV83kUPv", true))()
		end)
	end
end)

touchFlingBtn.MouseButton1Click:Connect(function()
	touchFlingAtivo = not touchFlingAtivo
	touchFlingBtn.Text = touchFlingAtivo and "Touch Fling: ON" or "Touch Fling: OFF"
	touchFlingBtn.BackgroundColor3 = touchFlingAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	pcall(function()
		if touchFlingAtivo then
			loadstring(game:HttpGet("https://pastebin.com/raw/LgZwZ7ZB", true))()
		end
	end)
end)

-- ==================== SISTEMA DE ESP & LINE ESP ====================
local function atualizarESP()
	for _, plr in pairs(Pessoas:GetPlayers()) do
		if plr ~= p then
			if espAtivo and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
				local box = espBoxes[plr]
				if not box or box.Parent ~= plr.Character then
					if box then box:Destroy() end
					box = Instance.new("Highlight")
					box.FillTransparency = 1
					box.OutlineTransparency = 0
					box.OutlineColor = Color3.fromRGB(255, 0, 0)
					box.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
					box.Adornee = plr.Character
					box.Parent = plr.Character
					espBoxes[plr] = box
				end
				
				local tag = espTags[plr]
				local head = plr.Character:FindFirstChild("Head")
				if head and (not tag or tag.Parent ~= head) then
					if tag then tag:Destroy() end
					tag = Instance.new("BillboardGui")
					tag.Size = UDim2.new(0, 100, 0, 40)
					tag.StudsOffset = Vector3.new(0, 2.5, 0)
					tag.AlwaysOnTop = true
					tag.Adornee = head
					
					local txt = Instance.new("TextLabel", tag)
					txt.Size = UDim2.new(1, 0, 1, 0)
					txt.BackgroundTransparency = 1
					txt.Text = "@" .. plr.Name
					txt.TextColor3 = Color3.fromRGB(255, 255, 255)
					txt.TextStrokeTransparency = 0
					txt.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
					txt.Font = Enum.Font.Code
					txt.TextSize = 14
					tag.Parent = head
					espTags[plr] = tag
				end
			else
				if espBoxes[plr] then espBoxes[plr]:Destroy() espBoxes[plr] = nil end
				if espTags[plr] then espTags[plr]:Destroy() espTags[plr] = nil end
			end
			
			if espLineAtivo and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
				local line = espTracerLines[plr]
				if not line then
					line = getgenv().MilkNovaLinha()
					line.Thickness = 1.5
					line.Color = Color3.fromRGB(255, 0, 0)
					line.Transparency = 1
					espTracerLines[plr] = line
				end
				local hrp = plr.Character.HumanoidRootPart
				local screenPos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
				if onScreen then
					line.From = Vector2.new(Camera.ViewportSize.X / 2, 0)
					line.To = Vector2.new(screenPos.X, screenPos.Y)
					line.Visible = true
				else
					line.Visible = false
				end
			else
				if espTracerLines[plr] then
					espTracerLines[plr].Visible = false
				end
			end
		end
	end
end

espBtn.MouseButton1Click:Connect(function()
	espAtivo = not espAtivo
	espBtn.Text = espAtivo and "ESP Box + @: ON" or "ESP Box + @: OFF"
	espBtn.BackgroundColor3 = espAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if not espAtivo then
		for _, b in pairs(espBoxes) do if b then b:Destroy() end end
		for _, t in pairs(espTags) do if t then t:Destroy() end end
		espBoxes = {}
		espTags = {}
	end
end)

espLineBtn.MouseButton1Click:Connect(function()
	espLineAtivo = not espLineAtivo
	espLineBtn.Text = espLineAtivo and "ESP Line Players: ON" or "ESP Line Players: OFF"
	espLineBtn.BackgroundColor3 = espLineAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if not espLineAtivo then
		for _, line in pairs(espTracerLines) do
			if line then line.Visible = false end
		end
	end
end)

infit.MouseButton1Click:Connect(function()
	infJumpAtivo = not infJumpAtivo
	infit.Text = infJumpAtivo and "Infit Jump: ON" or "Infit Jump: OFF"
	infit.BackgroundColor3 = infJumpAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
end)

UIS.JumpRequest:Connect(function()
	if infJumpAtivo and hum() then
		hum():ChangeState(Enum.HumanoidStateType.Jumping)
	end
end)

travarServeBtn.MouseButton1Click:Connect(function()
	travarServeAtivo = not travarServeAtivo
	travarServeBtn.Text = travarServeAtivo and "Cuidado vc vai ser lagado☢️: ON" or "Cuidado vc vai ser lagado☢️: OFF"
	travarServeBtn.BackgroundColor3 = travarServeAtivo and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if travarServeAtivo then
		tamanhosOriginaisParts = {}
		for _, obj in pairs(Workspace:GetDescendants()) do
			if obj:IsA("BasePart") then
				local isPlayerChar = false
				for _, pl in pairs(Pessoas:GetPlayers()) do
					if pl.Character and obj:IsDescendantOf(pl.Character) then
						isPlayerChar = true
						break
					end
				end
				if not isPlayerChar and obj.Size.Magnitude < 50 then
					tamanhosOriginaisParts[obj] = obj.Size
					obj.Size = Vector3.new(30, 30, 30)
				end
			end
		end
	else
		for obj, sz in pairs(tamanhosOriginaisParts) do
			if obj and obj.Parent then
				obj.Size = sz
			end
		end
		tamanhosOriginaisParts = {}
	end
end)

transMapBtn.MouseButton1Click:Connect(function()
	transparenciaAtiva = not transparenciaAtiva
	transMapBtn.Text = transparenciaAtiva and "Transparência: ON" or "Transparência: OFF"
	transMapBtn.BackgroundColor3 = transparenciaAtiva and Color3.fromRGB(180, 0, 0) or Color3.fromRGB(25, 25, 25)
	if transparenciaAtiva then
		originalTransparencias = {}
		for _, obj in pairs(Workspace:GetDescendants()) do
			if obj:IsA("BasePart") then
				local isPlayerChar = false
				for _, pl in pairs(Pessoas:GetPlayers()) do
					if pl.Character and obj:IsDescendantOf(pl.Character) then
						isPlayerChar = true
						break
					end
				end
				if not isPlayerChar and obj.Name ~= "HumanoidRootPart" then
					originalTransparencias[obj] = obj.Transparency
					obj.Transparency = 0.9
				end
			end
		end
	else
		for obj, trans in pairs(originalTransparencias) do
			if obj and obj.Parent then
				obj.Transparency = trans
			end
		end
		originalTransparencias = {}
	end
end)

allItensBtn.MouseButton1Click:Connect(function()
	pcall(function()
		loadstring(game:HttpGet("https://raw.githubusercontent.com/Ahma174/Fake-Gamepasses/refs/heads/main/V4"))()
	end)
end)

clickTpBtn.MouseButton1Click:Connect(function()
	local backpack = p:FindFirstChildOfClass("Backpack")
	if not backpack then return end
	if p.Character and p.Character:FindFirstChild("Click TP") or backpack:FindFirstChild("Click TP") then return end
	
	local tool = Instance.new("Tool")
	tool.Name = "Click TP"
	tool.RequiresHandle = false
	tool.Parent = backpack
	
	tool.Activated:Connect(function()
		local mouseTarget = Mouse.Target
		if mouseTarget then
			local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
			if hrp then
				hrp.CFrame = CFrame.new(Mouse.Hit.Position + Vector3.new(0, 3, 0))
			end
		end
	end)
end)

RunService.RenderStepped:Connect(function()
	local char = p.Character
	local h = hum()
	if h then
		if ws > 16 then h.WalkSpeed = ws end
		if jp > 50 then h.JumpPower = jp end
	end
	if invisivelAtivo and char then
		aplicarInvisibilidadePersonagem(true)
	end
	if noclipAtivo and char then
		for _, part in pairs(char:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = false
			end
		end
	end
	if hitboxSize > 2 then
		aplicarHitboxDireta()
	end
	if espAtivo or espLineAtivo then
		atualizarESP()
	end
	
	if not executandoTpTiroRetorno then
		if aimbotApenasAssassinoAtivo then
			fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
		elseif aimbotAtivo then
			fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
			local alvoParte = obterAlvoAimbotGeral()
			if alvoParte then
				Camera.CFrame = CFrame.new(Camera.CFrame.Position, alvoParte.Position)
			end
		else
			fovCircle.Visible = false
		end
	end

	if espectandoAtivo and jogadorSelecionado and jogadorSelecionado.Character then
		local targetHumanoid = jogadorSelecionado.Character:FindFirstChildOfClass("Humanoid")
		if targetHumanoid then
			Camera.CameraType = Enum.CameraType.Custom
			Camera.CameraSubject = targetHumanoid
		end
	end
end)

excluir.MouseButton1Click:Connect(function()
	pcall(function()
		if getgenv().MilkFarmCleanup then getgenv().MilkFarmCleanup() end
	end)
	for _, l in pairs(espTracerLines) do
		if l then l:Remove() end
	end
	for _, l in pairs(mm2TracerLines) do
		pcall(function() l:Remove() end)
	end
	fovCircle:Remove()
	pcall(function()
		local camadaDesenho = PlayerGui:FindFirstChild("xX_XxDesenho")
		if camadaDesenho then camadaDesenho:Destroy() end
	end)
	gui:Destroy()
end)
]==]
local fn, err = loadstring(P1 .. P2)
if not fn then
	warn("[xX_Xx Hub] erro ao montar o script: " .. tostring(err))
	return
end
fn()
