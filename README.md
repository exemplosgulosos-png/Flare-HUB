local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local Lighting = game:GetService("Lighting")
local Stats = game:GetService("Stats")
local HttpService = game:GetService("HttpService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer

local AnimationsEnabled = true
local ParticlesEnabled = true
local AutoRefresh = true
local RefreshInterval = 2

local Theme = {
	Background  = Color3.fromRGB(8, 6, 14),
	Surface     = Color3.fromRGB(15, 11, 24),
	Surface2    = Color3.fromRGB(22, 16, 34),
	Stroke      = Color3.fromRGB(120, 70, 220),
	Primary     = Color3.fromRGB(160, 80, 255),
	PrimaryDark = Color3.fromRGB(90, 40, 180),
	Accent      = Color3.fromRGB(210, 170, 255),
	White       = Color3.fromRGB(240, 238, 248),
	SubText     = Color3.fromRGB(165, 158, 190),
	Success     = Color3.fromRGB(90, 230, 150),
	Danger      = Color3.fromRGB(255, 90, 110),
	Warning     = Color3.fromRGB(255, 190, 90),
	FontMain    = Enum.Font.GothamBold,
	FontBody    = Enum.Font.Gotham,
	Radius      = 10,
}

local function New(className, props, parent)
	local inst = Instance.new(className)
	if props then
		for k, v in pairs(props) do
			if k ~= "Parent" then inst[k] = v end
		end
	end
	inst.Parent = parent
	return inst
end

local function Display(v)
	if v == nil or v == "" then return "—" end
	return tostring(v)
end

local function FormatRate(v)
	if type(v) ~= "number" then return "—" end
	if v >= 1e9 then return string.format("%.1fB/s", v / 1e9) end
	if v >= 1e6 then return string.format("%.0fM/s", v / 1e6) end
	return string.format("%.0f/s", v)
end

local Net = {}
Net.Capability = "none"

do
	local function tryCustom()
		local fns = { http_request, request, (syn and syn.request) or nil }
		for _, f in ipairs(fns) do
			if type(f) == "function" then return f end
		end
		return nil
	end
	local custom = tryCustom()
	if not game.HttpGetDisabled then
		Net.Capability = "native"
		Net.Request = function(url)
			local ok, res = pcall(function() return game:HttpGet(url) end)
			if ok then return res end
			return nil, "HttpGet falhou"
		end
	elseif custom then
		Net.Capability = "custom"
		Net.Request = function(url)
			local ok, res = pcall(custom, { Url = url, Method = "GET" })
			if ok and res then return (type(res) == "table" and res.Body) or res end
			return nil, "request falhou"
		end
	else
		Net.Request = function() return nil, "Sem capacidade HTTP neste ambiente" end
	end
end

local Animator = {}

local function info(speed)
	return TweenInfo.new(
		AnimationsEnabled and (speed or 0.28) or 0,
		Enum.EasingStyle.Quint,
		Enum.EasingDirection.Out
	)
end

function Animator.Tween(obj, props, speed)
	local t = TweenService:Create(obj, info(speed), props)
	t:Play()
	return t
end

function Animator.BindHover(button, stroke)
	button.MouseEnter:Connect(function()
		if stroke then Animator.Tween(stroke, { Transparency = 0 }, 0.15) end
		Animator.Tween(button, { Size = button.Size + UDim2.fromScale(0, 0.02) }, 0.15)
	end)
	button.MouseLeave:Connect(function()
		if stroke then Animator.Tween(stroke, { Transparency = 0.55 }, 0.2) end
		Animator.Tween(button, { Size = button.Size - UDim2.fromScale(0, 0.02) }, 0.2)
	end)
	button.MouseButton1Down:Connect(function()
		Animator.Tween(button, { Size = button.Size - UDim2.fromScale(0, 0.03) }, 0.08)
	end)
	button.MouseButton1Up:Connect(function()
		Animator.Tween(button, { Size = button.Size + UDim2.fromScale(0, 0.03) }, 0.08)
	end)
end

function Animator.OpenPanel(panel, scale)
	panel.Visible = true
	scale.Scale = 0.6
	panel.GroupTransparency = 1
	Animator.Tween(scale, { Scale = 1 }, 0.45)
	Animator.Tween(panel, { GroupTransparency = 0 }, 0.35)
end

function Animator.ClosePanel(panel, scale)
	Animator.Tween(scale, { Scale = 0.6 }, 0.25)
	Animator.Tween(panel, { GroupTransparency = 1 }, 0.25).Completed:Once(function()
		panel.Visible = false
	end)
end

function Animator.SwitchTab(container)
	container.GroupTransparency = 1
	Animator.Tween(container, { GroupTransparency = 0 }, 0.22)
end

function Animator.Pulse(obj, prop, from, to, dur)
	local going = true
	task.spawn(function()
		while going and obj.Parent do
			Animator.Tween(obj, { [prop] = to }, dur).Completed:Wait()
			if not (going and obj.Parent) then break end
			Animator.Tween(obj, { [prop] = from }, dur).Completed:Wait()
		end
	end)
	return { Stop = function() going = false end }
end

local UI = {}
UI.Connections = {}

function UI.Conn(signal, fn)
	local c = signal:Connect(fn)
	table.insert(UI.Connections, c)
	return c
end

function UI.Panel(parent, props)
	local f = New("Frame", props or {}, parent)
	f.BackgroundColor3 = f.BackgroundColor3 == Color3.new(1, 1, 1) and Theme.Surface or f.BackgroundColor3
	f.BorderSizePixel = 0
	New("UICorner", { CornerRadius = UDim.new(0, Theme.Radius) }, f)
	New("UIStroke", {
		Color = Theme.Stroke, Thickness = 1, Transparency = 0.55,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, f)
	return f
end

function UI.Text(parent, txt, size, color, props)
	local t = New("TextLabel", props or {}, parent)
	t.BackgroundTransparency = 1
	t.Font = props and props.Font or Theme.FontBody
	t.TextSize = size or 14
	t.TextColor3 = color or Theme.White
	t.Text = txt or ""
	return t
end

function UI.Button(parent, txt, props)
	local b = New("TextButton", props or {}, parent)
	b.BackgroundColor3 = b.BackgroundColor3 == Color3.new(1, 1, 1) and Theme.Surface2 or b.BackgroundColor3
	b.Font = Theme.FontMain
	b.TextSize = 14
	b.TextColor3 = Theme.White
	b.Text = txt
	b.AutoButtonColor = false
	b.BorderSizePixel = 0
	New("UICorner", { CornerRadius = UDim.new(0, 8) }, b)
	local grad = New("UIGradient", {
		Color = ColorSequence.new(Theme.PrimaryDark, Theme.Primary),
		Rotation = 15,
	}, b)
	local stroke = New("UIStroke", { Color = Theme.Primary, Thickness = 1, Transparency = 0.55 }, b)
	Animator.BindHover(b, stroke)
	task.spawn(function()
		while b.Parent do
			local t = TweenService:Create(grad, TweenInfo.new(2, Enum.EasingStyle.Linear), { Rotation = 375 })
			t:Play()
			t.Completed:Wait()
			grad.Rotation = 15
		end
	end)
	return b
end

function UI.Toggle(parent, label, initial, callback)
	local row = UI.Panel(parent, { Size = UDim2.new(1, 0, 0, 40), BackgroundTransparency = 0.2 })
	UI.Text(row, label, 13, Theme.White, {
		Position = UDim2.new(0, 12, 0, 0), Size = UDim2.new(0.7, 0, 1, 0),
		TextXAlignment = Enum.TextXAlignment.Left,
	})
	local knobHolder = New("TextButton", {
		Size = UDim2.new(0, 44, 0, 22), Position = UDim2.new(1, -54, 0.5, -11),
		BackgroundColor3 = initial and Theme.Primary or Theme.Surface2,
		Text = "", AutoButtonColor = false, BorderSizePixel = 0,
	}, row)
	New("UICorner", { CornerRadius = UDim.new(1, 0) }, knobHolder)
	local knob = New("Frame", {
		Size = UDim2.new(0, 16, 0, 16),
		Position = initial and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8),
		BackgroundColor3 = Theme.White, BorderSizePixel = 0,
	}, knobHolder)
	New("UICorner", { CornerRadius = UDim.new(1, 0) }, knob)
	local state = initial
	UI.Conn(knobHolder.MouseButton1Click, function()
		state = not state
		Animator.Tween(knobHolder, { BackgroundColor3 = state and Theme.Primary or Theme.Surface2 }, 0.2)
		Animator.Tween(knob, { Position = state and UDim2.new(1, -19, 0.5, -8) or UDim2.new(0, 3, 0.5, -8) }, 0.2)
		callback(state)
	end)
	return row
end

function UI.FlameLogo(parent, size)
	local holder = New("Frame", {
		Size = UDim2.fromOffset(size, size), BackgroundTransparency = 1,
		AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
	}, parent)
	local glow = New("Frame", {
		Size = UDim2.fromScale(1, 1), BackgroundColor3 = Theme.Primary,
		BackgroundTransparency = 0.75, BorderSizePixel = 0,
	}, holder)
	New("UICorner", { CornerRadius = UDim.new(1, 0) }, glow)
	local body = New("Frame", {
		Size = UDim2.fromScale(0.5, 0.5), Position = UDim2.fromScale(0.25, 0.3),
		Rotation = 45, BackgroundColor3 = Theme.Primary, BorderSizePixel = 0,
	}, holder)
	New("UICorner", { CornerRadius = UDim.new(0, 4) }, body)
	New("UIGradient", {
		Color = ColorSequence.new(Color3.fromRGB(230, 200, 255), Theme.PrimaryDark), Rotation = 90,
	}, body)
	local core = New("Frame", {
		Size = UDim2.fromScale(0.24, 0.24), Position = UDim2.fromScale(0.38, 0.42),
		Rotation = 45, BackgroundColor3 = Theme.Accent, BorderSizePixel = 0,
	}, holder)
	New("UICorner", { CornerRadius = UDim.new(0, 3) }, core)
	Animator.Pulse(glow, "BackgroundTransparency", 0.75, 0.45, 0.9)
	task.spawn(function()
		while core.Parent do
			Animator.Tween(core, { Size = UDim2.fromScale(0.3, 0.3), Position = UDim2.fromScale(0.35, 0.38) }, 0.6).Completed:Wait()
			if not core.Parent then break end
			Animator.Tween(core, { Size = UDim2.fromScale(0.24, 0.24), Position = UDim2.fromScale(0.38, 0.42) }, 0.6).Completed:Wait()
		end
	end)
	return holder
end

local Particles = {}
Particles.Active = {}

function Particles.Start(container, count)
	Particles.Stop()
	if not ParticlesEnabled then return end
	for i = 1, (count or 14) do
		local p = New("Frame", {
			Size = UDim2.fromOffset(3, 3),
			Position = UDim2.new(math.random(), 0, 1.05, 0),
			BackgroundColor3 = i % 3 == 0 and Theme.Accent or Theme.Primary,
			BackgroundTransparency = 0.5, BorderSizePixel = 0, ZIndex = 0,
		}, container)
		New("UICorner", { CornerRadius = UDim.new(1, 0) }, p)
		local running = true
		local cycle
		cycle = function()
			if not running or not p.Parent then return end
			p.Position = UDim2.new(math.random(), 0, 1.05, 0)
			p.BackgroundTransparency = 0.5
			local t = TweenService:Create(p, TweenInfo.new(math.random(4, 8), Enum.EasingStyle.Linear), {
				Position = UDim2.new(p.Position.X.Scale, 0, -0.05, 0),
				BackgroundTransparency = 1,
			})
			t:Play()
			t.Completed:Once(cycle)
		end
		table.insert(Particles.Active, {
			Stop = function() running = false p:Destroy() end,
		})
		task.delay(i * 0.3, cycle)
	end
end

function Particles.Stop()
	for _, p in ipairs(Particles.Active) do pcall(p.Stop) end
	table.clear(Particles.Active)
end

local Performance = {}
Performance.Active = false
Performance.ReducedCount = 0
Performance.SavedEmitters = {}
Performance.SavedEffects = {}
Performance.FPS = 0
Performance.Ping = nil
Performance.Memory = nil

local renderConn = nil
local fpsAccum, fpsFrames = 0, 0

function Performance.ReduceEmitters()
	local count = 0
	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("ParticleEmitter") and obj.Enabled and obj.Rate > 0 then
			table.insert(Performance.SavedEmitters, { emitter = obj, rate = obj.Rate })
			obj.Rate = obj.Rate * 0.15
			count += 1
			if count >= 400 then break end
		end
	end
	return count
end

function Performance.ReduceLighting()
	local count = 0
	for _, eff in ipairs(Lighting:GetChildren()) do
		if eff:IsA("PostEffect") then
			table.insert(Performance.SavedEffects, { effect = eff, enabled = eff.Enabled })
			eff.Enabled = false
			count += 1
		end
	end
	return count
end

function Performance.Enable()
	if Performance.Active then return end
	Performance.Active = true
	Performance.ReducedCount = 0
	Performance.ReducedCount += Performance.ReduceEmitters()
	Performance.ReducedCount += Performance.ReduceLighting()
end

function Performance.Disable()
	Performance.Active = false
	for _, e in ipairs(Performance.SavedEmitters) do
		pcall(function() e.emitter.Rate = e.rate end)
	end
	table.clear(Performance.SavedEmitters)
	for _, e in ipairs(Performance.SavedEffects) do
		pcall(function() e.effect.Enabled = e.enabled end)
	end
	table.clear(Performance.SavedEffects)
	Performance.ReducedCount = 0
end

function Performance.StartMetrics(onUpdate)
	Performance.StopMetrics()
	fpsAccum, fpsFrames = 0, 0
	renderConn = RunService.RenderStepped:Connect(function(dt)
		fpsAccum += dt
		fpsFrames += 1
		if fpsAccum >= 0.5 then
			Performance.FPS = math.floor(fpsFrames / fpsAccum + 0.5)
			fpsAccum, fpsFrames = 0, 0
			onUpdate()
		end
	end)
	task.spawn(function()
		while renderConn and renderConn.Connected do
			pcall(function() Performance.Ping = math.floor(LocalPlayer:GetNetworkPing() * 1000) end)
			pcall(function() Performance.Memory = Stats:GetTotalMemoryUsageMb() end)
			onUpdate()
			task.wait(3)
		end
	end)
end

function Performance.StopMetrics()
	if renderConn then renderConn:Disconnect() renderConn = nil end
end

local Scanner = {}
Scanner.PlaceId = game.PlaceId
Scanner.LastUpdate = nil
Scanner.Connected = false
Scanner.Servers = {}
Scanner.RateFilter = 0
Scanner.CustomEndpoint = ""
Scanner.RateFilters = { 0, 100e6, 500e6, 1e9, 10e9, 50e9, 100e9 }

function Scanner.Fetch()
	if Net.Capability == "none" then
		return nil, "Sem capacidade de rede neste ambiente"
	end
	local url = ("https://games.roblox.com/v1/games/%d/servers/Public?limit=100&excludeFullGames=true")
		:format(Scanner.PlaceId)
	local body, err = Net.Request(url)
	if not body then return nil, err or "Falha na requisição" end
	local ok, data = pcall(function() return HttpService:JSONDecode(body) end)
	if not ok or type(data) ~= "table" or type(data.data) ~= "table" then
		return nil, "Resposta inválida da API"
	end
	Scanner.Connected = true
	return data.data
end

function Scanner.EnrichCustom(servers)
	local ep = Scanner.CustomEndpoint
	if ep == nil or ep == "" then return end
	local body = Net.Request(ep)
	if not body then return end
	local ok, list = pcall(function() return HttpService:JSONDecode(body) end)
	if not ok or type(list) ~= "table" then return end
	local map = {}
	for _, e in ipairs(list) do
		if type(e) == "table" and e.jobId then map[tostring(e.jobId)] = e end
	end
	for _, s in ipairs(servers) do
		local extra = map[tostring(s.id)]
		if extra then
			s.brainrots = extra.brainrots
			s.rate = tonumber(extra.rate)
			s.mutation = extra.mutation
			s.event = extra.event
			s.image = extra.image
		end
	end
end

function Scanner.ApplyFilter(servers)
	if Scanner.RateFilter <= 0 then return servers end
	local out = {}
	for _, s in ipairs(servers) do
		if type(s.rate) == "number" and s.rate >= Scanner.RateFilter then
			table.insert(out, s)
		end
	end
	return out
end

function Scanner.Join(jobId)
	if type(jobId) ~= "string" or jobId == "" then return end
	pcall(function()
		TeleportService:TeleportToPlaceInstance(Scanner.PlaceId, jobId, LocalPlayer)
	end)
end

local App = {}
App.Running = false
App.CurrentTab = nil
App.TabContent = {}
App.Buttons = {}
App.ServerRows = {}
App.PulseHandles = {}

local TABS = { "Dashboard", "Server Scanner", "Brainrot Finder", "Events", "Mutations", "Performance", "Settings", "About" }

local function nowStr()
	return os.date("%H:%M:%S")
end

function App.Build()
	local gui = New("ScreenGui", {
		Name = "FLARE_HUB", ResetOnSpawn = false, IgnoreGuiInset = true,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	}, LocalPlayer:WaitForChild("PlayerGui"))
	App.Gui = gui

	local scaleHolder = New("Frame", {
		Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
	}, gui)
	local scale = New("UIScale", { Scale = 1 }, scaleHolder)

	New("Frame", {
		Size = UDim2.fromScale(1, 1), BackgroundColor3 = Color3.new(0, 0, 0),
		BackgroundTransparency = 0.45, BorderSizePixel = 0,
	}, scaleHolder)

	local panel = New("Frame", {
		Size = UDim2.fromScale(0.72, 0.78),
		Position = UDim2.fromScale(0.5, 0.5), AnchorPoint = Vector2.new(0.5, 0.5),
		BackgroundColor3 = Theme.Background, BorderSizePixel = 0,
	}, scaleHolder)
	New("UICorner", { CornerRadius = UDim.new(0, 14) }, panel)
	New("UIStroke", { Color = Theme.Primary, Thickness = 1.5, Transparency = 0.4 }, panel)
	New("UIGradient", {
		Color = ColorSequence.new(Theme.Surface, Theme.Background), Rotation = 90,
	}, panel)

	local vp = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1280, 720)
	if vp.X < 700 then
		panel.Size = UDim2.fromScale(0.96, 0.9)
	end

	App.Panel = panel
	App.PanelScale = scale

	local header = New("Frame", {
		Size = UDim2.new(1, 0, 0, 58), BackgroundTransparency = 1,
	}, panel)
	local logo = UI.FlameLogo(header, 40)
	logo.Position = UDim2.new(0, 34, 0.5, 0)
	UI.Text(header, "FLARE HUB", 22, Theme.White, {
		Position = UDim2.new(0, 62, 0, 8), Size = UDim2.new(0, 200, 0, 26),
		Font = Theme.FontMain, TextXAlignment = Enum.TextXAlignment.Left,
	})
	UI.Text(header, "Ultimate Brainrot Server Finder & Performance Hub  •  by Levi & 19nycxs", 11, Theme.SubText, {
		Position = UDim2.new(0, 64, 0, 32), Size = UDim2.new(0.6, 0, 0, 16),
		TextXAlignment = Enum.TextXAlignment.Left,
	})
	local closeBtn = UI.Button(header, "✕", {
		Size = UDim2.new(0, 34, 0, 34), Position = UDim2.new(1, -46, 0, 12),
		TextColor3 = Theme.Danger,
	})
	UI.Conn(closeBtn.MouseButton1Click, function() App.Toggle() end)

	App.ConnDot = New("Frame", {
		Size = UDim2.fromOffset(9, 9), Position = UDim2.new(1, -120, 0, 24),
		BackgroundColor3 = Theme.Danger, BorderSizePixel = 0,
	}, header)
	New("UICorner", { CornerRadius = UDim.new(1, 0) }, App.ConnDot)
	App.PulseHandles.connDot = Animator.Pulse(App.ConnDot, "BackgroundTransparency", 0, 0.5, 0.7)

	local sidebar = New("Frame", {
		Size = UDim2.new(0, 190, 1, -58), Position = UDim2.new(0, 0, 0, 58),
		BackgroundTransparency = 1,
	}, panel)
	New("UIListLayout", {
		Padding = UDim.new(0, 6), HorizontalAlignment = Enum.HorizontalAlignment.Center,
	}, sidebar)
	New("UIPadding", { PaddingTop = 10 }, sidebar)

	for _, name in ipairs(TABS) do
		local btn = UI.Button(sidebar, name, { Size = UDim2.new(1, -20, 0, 38) })
		App.Buttons[name] = btn
		UI.Conn(btn.MouseButton1Click, function() App.SwitchTab(name) end)
	end

	local content = New("Frame", {
		Size = UDim2.new(1, -200, 1, -68), Position = UDim2.new(0, 192, 0, 60),
		BackgroundTransparency = 1, ClipsDescendants = true,
	}, panel)

	for _, name in ipairs(TABS) do
		local c = New("CanvasGroup", {
			Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1,
			Visible = false, GroupTransparency = 0,
		}, content)
		App.TabContent[name] = c
	end

	App.StatusBar = UI.Text(panel, "", 11, Theme.SubText, {
		Position = UDim2.new(0, 12, 1, -22), Size = UDim2.new(1, -24, 0, 16),
		TextXAlignment = Enum.TextXAlignment.Left,
	})

	Animator.OpenPanel(panel, scale)
	Particles.Start(panel, 14)
end

function App.Toggle()
	if not App.Panel then return end
	if App.Panel.Visible then
		Animator.ClosePanel(App.Panel, App.PanelScale)
	else
		Animator.OpenPanel(App.Panel, App.PanelScale)
	end
end

function App.SwitchTab(name)
	if App.CurrentTab == name then return end
	for n, btn in pairs(App.Buttons) do
		Animator.Tween(btn, {
			BackgroundColor3 = n == name and Theme.PrimaryDark or Theme.Surface2,
			TextColor3 = n == name and Theme.Accent or Theme.White,
		}, 0.2)
	end
	local old = App.CurrentTab and App.TabContent[App.CurrentTab]
	if old then old.Visible = false end
	App.CurrentTab = name
	local c = App.TabContent[name]
	c.Visible = true
	Animator.SwitchTab(c)
	if App.Renderers[name] then App.Renderers[name](c) end
end

function App.UpdateStatus(txt)
	if App.StatusBar then App.StatusBar.Text = txt end
end

function App.UpdateConnDot()
	if not App.ConnDot then return end
	App.ConnDot.BackgroundColor3 = Scanner.Connected and Theme.Success or Theme.Danger
end

App.Renderers = {}

function App.Renderers.Dashboard(c)
	if c:GetAttribute("Built") then return end
	c:SetAttribute("Built", true)
	local holder = UI.Panel(c, { Size = UDim2.new(1, -24, 1, -24), Position = UDim2.fromOffset(12, 12) })
	local logo = UI.FlameLogo(holder, 90)
	logo.Position = UDim2.new(0.5, 0, 0, 120)
	UI.Text(holder, "FLARE HUB", 28, Theme.White, {
		Position = UDim2.new(0, 0, 0, 180), Size = UDim2.new(1, 0, 0, 34), Font = Theme.FontMain,
	})
	UI.Text(holder, "Bem-vindo, " .. LocalPlayer.Name, 14, Theme.Accent, {
		Position = UDim2.new(0, 0, 0, 214), Size = UDim2.new(1, 0, 0, 20),
	})
	local stats = UI.Panel(holder, { Size = UDim2.new(1, -40, 0, 90), Position = UDim2.new(0, 20, 0, 260) })
	App.DashFPS    = UI.Text(stats, "FPS: —", 16, Theme.White, { Position = UDim2.
