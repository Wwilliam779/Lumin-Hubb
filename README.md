-- ==========================================
-- SERVIÇOS E VARIÁVEIS BASE
-- ==========================================
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local Lighting = game:GetService("Lighting")
local TweenService = game:GetService("TweenService")
local ProximityPromptService = game:GetService("ProximityPromptService")

local localPlayer = Players.LocalPlayer
local playerGui = localPlayer:WaitForChild("PlayerGui")

local CONFIG = {
	HubTitle = "Lumin Hub",
	HubSubtitle = "ESP & Visual",
	HubVersion = "v4.2",
	TitleFont = Enum.Font.Michroma,
	TitleSize = 11,
	WelcomeEnabled = true,
	WelcomeSeconds = 2.2,
	WelcomeText = "Bem-vindo",
	ToggleKey = Enum.KeyCode.RightShift,
	EspOutlineTransparency = 0,
	EspMaxDistance = 220,
	EspScanChunkSize = 110,
	PlayerEspColor = Color3.fromRGB(0, 220, 255),
	MonsterEspColor = Color3.fromRGB(255, 45, 85),
	HighValueMin = 1000,
	HighValueMax = 10000,
	HighValueAuraColor = Color3.fromRGB(255, 40, 210),
	UltraValueThreshold = 10000,
	UltraBlackAuraColor = Color3.fromRGB(10, 10, 12),
	UltraBlackTagColor = Color3.fromRGB(255, 255, 255),

	GoldValueMin = 4000,
	GoldColor = Color3.fromRGB(255, 200, 30),

	CreatureNames = {},
	CreatureStickySeconds = 6,
	CreatureIgnoreDistance = false,
	MaxHighlights = 30,
	CreatureMinHeight = 9,
	TagBgBoost = 0.12,
	TagScaleRefDistance = 60,
	TagMinScale = 0.5,

	-- Auto-clique perto de criatura
	AutoClickDistance = 15,
	AutoClickInterval = 0.08,

	-- Automação de coleta de loot/itens (até 4x)
	FastPickupMultiplier = 4, -- 1, 2, 3 ou 4
	AutoPickupRange = 14      -- distância (studs) para auto-pegar quando ativado
}

local KNOWN_MONSTERS = {
	["weeping"] = true, ["hare"] = true, ["melted"] = true, ["goated"] = true,
	["mildew"] = true, ["rusted"] = true, ["broodmother"] = true, ["porcelain"] = true,
	["widow"] = true, ["buried"] = true, ["nightmare"] = true, ["aberration"] = true,
	["carcass"] = true, ["albino"] = true, ["mangy"] = true, ["watcher"] = true,
	["scarecrow"] = true, ["flayed"] = true, ["pallid"] = true, ["locust"] = true,
	["wendell"] = true, ["rictus"] = true, ["hollow"] = true, ["monster"] = true,
	["entity"] = true, ["enemy"] = true
}

local state = {
	espEnabled = false,
	espLoot = false,
	espPlayers = false,
	espCreatures = false,
	autoClickCreature = false,
	fastPickupEnabled = false,
	autoPickupNearby = false,
	fullbrightEnabled = false,
	exitHotkeyEnabled = false,
	unloaded = false
}

local allConnections = {}
local espConnections = {}
local trackedItems = {}
local trackedPlayers = {}
local trackedMonsters = {}
local espScanThread = nil
local espVisThread = nil
local espScaleThread = nil
local fullbrightConns = {}
local savedLighting = nil
local isScanning = false
local screenGui = nil

local function trackConn(conn)
	table.insert(allConnections, conn)
	return conn
end

local function tagBg(base)
	return math.clamp(base + CONFIG.TagBgBoost, 0, 1)
end

-- ==========================================
-- FAIXAS DE COR POR VALOR + AURAS
-- ==========================================
local function isGoldValueItem(value)
	return value >= CONFIG.GoldValueMin
end

local function isUltraValueItem(value)
	return value > CONFIG.UltraValueThreshold
end

local function isHighValueItem(value)
	return value >= CONFIG.HighValueMin and value <= CONFIG.HighValueMax
end

local function getColorByValue(value)
	if isGoldValueItem(value) then
		return CONFIG.GoldColor
	elseif isUltraValueItem(value) then
		return CONFIG.UltraBlackAuraColor
	elseif isHighValueItem(value) then
		return CONFIG.HighValueAuraColor
	elseif value >= 700 then
		return Color3.fromRGB(255, 225, 35)
	elseif value >= 500 then
		return Color3.fromRGB(170, 65, 255)
	elseif value >= 400 then
		return Color3.fromRGB(255, 55, 55)
	elseif value >= 300 then
		return Color3.fromRGB(245, 245, 250)
	elseif value >= 200 then
		return Color3.fromRGB(55, 145, 255)
	else
		return Color3.fromRGB(55, 225, 95)
	end
end

local function extractDollarValue(raw)
	if typeof(raw) == "number" then
		return raw
	end
	if typeof(raw) ~= "string" then
		return nil
	end

	local dollarMatch = raw:match("%$%s*([%d%,%.]+)")
	if dollarMatch then
		return tonumber((dollarMatch:gsub(",", "")))
	end

	local plainNum = raw:match("^%s*(%d+%.?%d*)%s*$")
	return plainNum and tonumber(plainNum) or nil
end

local function createOutlineEsp(adornee, anchorPart, text, color, sizeX, sizeY, offsetY, fillTransp, fillColor)
	if not adornee or not anchorPart or not adornee.Parent or not anchorPart.Parent then
		return nil
	end

	local highlight = Instance.new("Highlight")
	highlight.Name = "CustomOutline_ESP"
	highlight.FillTransparency = fillTransp or 1
	highlight.FillColor = fillColor or color
	highlight.OutlineTransparency = CONFIG.EspOutlineTransparency
	highlight.OutlineColor = color
	highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	highlight.Adornee = adornee
	highlight.Parent = adornee

	local billboard = Instance.new("BillboardGui")
	billboard.Name = "CustomTag_ESP"
	billboard.Size = UDim2.new(0, sizeX or 100, 0, sizeY or 20)
	billboard.StudsOffset = Vector3.new(0, offsetY or 2.0, 0)
	billboard.AlwaysOnTop = true
	billboard.Adornee = anchorPart
	billboard.Parent = anchorPart

	local label = Instance.new("TextLabel")
	label.Name = "TagLabel"
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = tagBg(0.35)
	label.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
	label.TextScaled = true
	label.Font = Enum.Font.GothamBold
	label.TextColor3 = color
	label.Text = text
	label.Parent = billboard

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 5)
	corner.Parent = label

	return {
		highlight = highlight,
		billboard = billboard,
		label = label,
		part = anchorPart,
		baseW = sizeX or 100,
		baseH = sizeY or 20
	}
end

local function destroyEspEntry(entry)
	if not entry then return end
	if entry.blackBox then entry.blackBox:Destroy() end
	if entry.auraLight then entry.auraLight:Destroy() end
	if entry.highlight then entry.highlight:Destroy() end
	if entry.billboard then entry.billboard:Destroy() end
end

local function setBaseSize(entry, w, h)
	entry.baseW = w
	entry.baseH = h
	entry.billboard.Size = UDim2.new(0, w, 0, h)
end

-- ==========================================
-- AUXILIARES DE OBJETOS / MONSTROS / ITENS
-- ==========================================
local function isLocalPlayerModel(obj)
	if not obj then return false end
	local char = localPlayer.Character
	if char and (obj == char or obj:IsDescendantOf(char)) then
		return true
	end
	if obj.Name == localPlayer.Name or obj.Name == localPlayer.DisplayName then
		if obj:IsA("Model") and obj:FindFirstChildOfClass("Humanoid") then
			return true
		end
	end
	return false
end

local function isInvalidRoot(obj)
	if not obj or obj == Workspace or obj:IsA("Folder") then return true end
	if isLocalPlayerModel(obj) then return true end

	local lower = obj.Name:lower()
	if lower == "map" or lower == "world" or lower == "terrain" or lower == "items" or lower == "loot" or lower == "spawns" or lower == "monsters" or lower == "enemies" then
		return true
	end

	return false
end

local function getRootObject(instance)
	local current = instance
	local best = nil

	while current and current ~= Workspace do
		if (current:IsA("Model") or current:IsA("BasePart") or current:IsA("Tool")) and not isInvalidRoot(current) then
			best = current
		end
		current = current.Parent
	end

	return best
end

local function getAnchorPart(obj)
	if not obj then return nil end
	if obj:IsA("BasePart") then
		return obj
	elseif obj:IsA("Model") then
		return obj.PrimaryPart
			or obj:FindFirstChild("HumanoidRootPart")
			or obj:FindFirstChild("Head")
			or obj:FindFirstChild("Torso")
			or obj:FindFirstChild("UpperTorso")
			or obj:FindFirstChildWhichIsA("BasePart", true)
	elseif obj:IsA("Tool") then
		return obj:FindFirstChild("Handle") or obj:FindFirstChildWhichIsA("BasePart", true)
	end
	return nil
end

local function inspectMonster(obj)
	if not obj or not obj.Parent or not obj:IsA("Model") then return nil end
	if Players:GetPlayerFromCharacter(obj) then return nil end
	if isLocalPlayerModel(obj) then return nil end

	local hasPrompt = obj:FindFirstChildWhichIsA("ProximityPrompt", true) ~= nil
	if hasPrompt then
		for attrName in pairs(obj:GetAttributes()) do
			local lowerAttr = attrName:lower()
			if lowerAttr:find("val") or lowerAttr:find("price") or lowerAttr:find("worth") or lowerAttr:find("cost") then
				return nil
			end
		end
	end

	local lowerName = obj.Name:lower()
	local matchedName = nil

	for monsterKey in pairs(KNOWN_MONSTERS) do
		if lowerName:find(monsterKey, 1, true) then
			matchedName = obj.Name
			break
		end
	end

	if not matchedName and not hasPrompt then
		local hasHumanoid = obj:FindFirstChildOfClass("Humanoid") ~= nil
		local hasAnimController = obj:FindFirstChildOfClass("AnimationController") ~= nil
		if hasHumanoid or hasAnimController then
			matchedName = obj.Name
		end
	end

	if not matchedName then return nil end

	local anchor = getAnchorPart(obj)
	if not anchor then return nil end

	return {
		root = obj,
		name = matchedName,
		part = anchor
	}
end

local function inspectPromptItem(prompt)
	if not prompt or not prompt.Parent then return nil end
	local itemObj = getRootObject(prompt)
	if not itemObj or not itemObj.Parent then return nil end
	if itemObj:IsA("Model") and inspectMonster(itemObj) then return nil end

	local anchor = getAnchorPart(itemObj)
	if not anchor then return nil end

	local value = extractDollarValue(prompt.ObjectText) or extractDollarValue(prompt.ActionText)

	if not value then
		for attrName, attrVal in pairs(prompt:GetAttributes()) do
			local lower = attrName:lower()
			if lower:find("val") or lower:find("price") or lower:find("worth") or lower:find("cost") or lower:find("cash") or lower:find("money") then
				value = extractDollarValue(attrVal)
				if value then break end
			end
		end
	end

	if not value then
		for attrName, attrVal in pairs(itemObj:GetAttributes()) do
			local lower = attrName:lower()
			if lower:find("val") or lower:find("price") or lower:find("worth") or lower:find("cost") or lower:find("cash") or lower:find("money") then
				value = extractDollarValue(attrVal)
				if value then break end
			end
		end
	end

	if not value or value <= 0 then
		return nil
	end

	return {
		root = itemObj,
		value = value,
		adornee = itemObj:IsA("Model") and itemObj or anchor,
		part = anchor
	}
end

-- ==========================================
-- ESP (PLAYERS + CRIATURAS + LOOT)
-- ==========================================
local function clearPlayerEsp(player)
	local entry = trackedPlayers[player]
	if entry then
		destroyEspEntry(entry)
		trackedPlayers[player] = nil
	end
end

local CREATURE_TEAM_WORDS = { "monster", "creature", "entity", "enemy", "beast", "killer", "monstro", "criatura" }
local CREATURE_WORDS = { "entity", "monster", "creature", "beast", "enemy", "killer", "monstro", "criatura" }

local function textHasCreatureWord(text)
	local lower = tostring(text):lower()
	for _, word in ipairs(CREATURE_WORDS) do
		if lower:find(word, 1, true) then
			return true
		end
	end
	return false
end

local function isTruthyValue(value)
	return value ~= nil and value ~= false and value ~= 0 and value ~= ""
end

local function instanceSignalsCreature(inst)
	if not inst then return false end

	for attrName, attrValue in pairs(inst:GetAttributes()) do
		if textHasCreatureWord(attrName) and isTruthyValue(attrValue) then
			return true
		end
		if typeof(attrValue) == "string" and textHasCreatureWord(attrValue) then
			return true
		end
	end

	for _, child in ipairs(inst:GetChildren()) do
		if child:IsA("StringValue") and textHasCreatureWord(child.Value) then
			return true
		end
		if child:IsA("ValueBase") and textHasCreatureWord(child.Name) and isTruthyValue(child.Value) then
			return true
		end
	end

	return false
end

local function getCharacterHeight(char)
	if not char or not char:IsA("Model") then return nil end
	local ok, size = pcall(function() return char:GetExtentsSize() end)
	if ok and size then
		return size.Y
	end
	return nil
end

local function getCreatureSignals(player, char, height)
	local sig = {}

	local names = { player.Name:lower(), player.DisplayName:lower(), char.Name:lower() }
	for _, listed in ipairs(CONFIG.CreatureNames) do
		local lowerListed = tostring(listed):lower()
		for _, n in ipairs(names) do
			if n == lowerListed then
				sig.manual = true
			end
		end
	end

	if instanceSignalsCreature(player)
		or instanceSignalsCreature(char)
		or instanceSignalsCreature(char:FindFirstChildOfClass("Humanoid")) then
		sig.attr = true
	end

	local ancestor = char.Parent
	while ancestor and ancestor ~= Workspace do
		if textHasCreatureWord(ancestor.Name) then
			sig.folder = true
			break
		end
		ancestor = ancestor.Parent
	end

	if CONFIG.CreatureMinHeight and CONFIG.CreatureMinHeight > 0 and height and height >= CONFIG.CreatureMinHeight then
		sig.size = true
	end

	if char.Name ~= player.Name and char.Name ~= player.DisplayName then
		local lowerName = char.Name:lower()
		for key in pairs(KNOWN_MONSTERS) do
			if lowerName:find(key, 1, true) then
				sig.name = true
				break
			end
		end
	end

	local team = player.Team
	if team then
		local teamName = team.Name:lower()
		for _, word in ipairs(CREATURE_TEAM_WORDS) do
			if teamName:find(word, 1, true) then
				sig.team = true
				break
			end
		end
	end

	return sig
end

local creatureCache = {}
local creatureSignalText = {}
local creatureLastSeen = {}
local creatureCacheTime = 0

local function computeCreatureCache(force)
	local now = os.clock()
	if not force and now - creatureCacheTime < 0.4 then return end
	creatureCacheTime = now
	table.clear(creatureCache)
	table.clear(creatureSignalText)

	local list, heights, counts = {}, {}, {}
	local total = 0

	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		if char and char.Parent then
			total += 1
			local height = getCharacterHeight(char)
			if height then table.insert(heights, height) end
			list[plr] = { sig = getCreatureSignals(plr, char, height), height = height }
		end
	end

	for plr, info in pairs(list) do
		if info.height then
			local others = {}
			for plr2, info2 in pairs(list) do
				if plr2 ~= plr and info2.height then
					table.insert(others, info2.height)
				end
			end
			if #others >= 1 then
				table.sort(others)
				local median = others[math.ceil(#others / 2)]
				if info.height >= median * 1.5 and info.height - median >= 2.5 then
					info.sig.relsize = true
				end
			end
		end
	end

	for _, info in pairs(list) do
		for key in pairs(info.sig) do
			counts[key] = (counts[key] or 0) + 1
		end
	end

	local limit = math.max(1, math.floor(total * 0.4))
	for plr, info in pairs(list) do
		local isCreature = false
		local parts = {}
		for key in pairs(info.sig) do
			table.insert(parts, key .. "(" .. counts[key] .. "/" .. total .. ")")
			if key == "manual" or counts[key] <= limit then
				isCreature = true
			end
		end
		table.sort(parts)
		if isCreature then
			creatureLastSeen[plr] = now
		elseif creatureLastSeen[plr] and now - creatureLastSeen[plr] < CONFIG.CreatureStickySeconds then
			isCreature = true
		end
		creatureCache[plr] = isCreature
		creatureSignalText[plr] = #parts > 0 and table.concat(parts, " ") or "nenhuma"
	end
end

local function attrString(inst)
	if not inst then return "-" end
	local parts = {}
	for k, v in pairs(inst:GetAttributes()) do
		table.insert(parts, tostring(k) .. "=" .. tostring(v))
	end
	table.sort(parts)
	return #parts > 0 and table.concat(parts, ", ") or "-"
end

local function valuesString(inst)
	if not inst then return "-" end
	local parts = {}
	for _, child in ipairs(inst:GetChildren()) do
		if child:IsA("ValueBase") then
			table.insert(parts, child.Name .. "=" .. tostring(child.Value))
		end
	end
	table.sort(parts)
	return #parts > 0 and table.concat(parts, ", ") or "-"
end

local function buildDiagnosticText()
	computeCreatureCache(true)
	local lines = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		local char = plr.Character
		local height = char and getCharacterHeight(char)
		table.insert(lines, string.format("%s  [%s]", plr.Name, creatureCache[plr] and "CRIATURA" or "player"))
		table.insert(lines, "  time: " .. (plr.Team and plr.Team.Name or "-")
			.. " | altura: " .. (height and string.format("%.1f", height) or "-")
			.. " | pasta: " .. (char and char.Parent and char.Parent.Name or "-"))
		table.insert(lines, "  pistas: " .. (creatureSignalText[plr] or "-"))
		table.insert(lines, "  attr jogador: " .. attrString(plr))
		table.insert(lines, "  valores jogador: " .. valuesString(plr))
		table.insert(lines, "  attr personagem: " .. attrString(char))
		table.insert(lines, "")
	end
	return table.concat(lines, "\n")
end

local function isCreatureCharacter(player, char)
	computeCreatureCache()
	return creatureCache[player] == true
end

local function updatePlayerEsp(player)
	if state.unloaded or not player or not player.Parent or player == localPlayer then
		clearPlayerEsp(player)
		return
	end

	local char = player.Character
	if not char or not char.Parent or (localPlayer.Character and char == localPlayer.Character) then
		clearPlayerEsp(player)
		return
	end

	local anchor = getAnchorPart(char)
	if not anchor then
		return
	end

	local creature = isCreatureCharacter(player, char)
	if (creature and not state.espCreatures) or (not creature and not state.espPlayers) then
		clearPlayerEsp(player)
		return
	end

	local entry = trackedPlayers[player]
	if entry and entry.isCreature ~= creature then
		clearPlayerEsp(player)
		entry = nil
	end

	if not entry then
		if creature then
			entry = createOutlineEsp(char, anchor, char.Name:upper(), CONFIG.MonsterEspColor, 130, 22, 3.0, 1)
		else
			entry = createOutlineEsp(char, anchor, player.DisplayName, CONFIG.PlayerEspColor, 115, 20, 2.6, 1)
		end
		if entry then
			entry.isCreature = creature
			trackedPlayers[player] = entry
		end
	else
		if entry.highlight.Adornee ~= char then
			entry.highlight.Adornee = char
		end
		if entry.billboard.Adornee ~= anchor then
			entry.billboard.Adornee = anchor
		end
		entry.part = anchor
	end
end

local function refreshAllPlayersEsp()
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= localPlayer then
			updatePlayerEsp(plr)
		end
	end
end

local function clearMonsterEsp(rootObj)
	local entry = trackedMonsters[rootObj]
	if entry then
		destroyEspEntry(entry)
		trackedMonsters[rootObj] = nil
	end
end

local function applyOrUpdateMonsterEsp(info)
	if not info or not info.root or not info.part or not info.root.Parent then return end

	local entry = trackedMonsters[info.root]
	if not entry then
		entry = createOutlineEsp(info.root, info.part, info.name:upper(), CONFIG.MonsterEspColor, 130, 22, 3.0, 1)
		if entry then
			trackedMonsters[info.root] = entry
		end
	else
		entry.part = info.part
		entry.billboard.Adornee = info.part
	end
end

local function clearItemEsp(rootObj)
	local entry = trackedItems[rootObj]
	if entry then
		destroyEspEntry(entry)
		trackedItems[rootObj] = nil
	end
end

local function applyItemAuraEffects(entry, info)
	local part = info.part
	if not entry or not part or not part.Parent then return end

	local goldItem = isGoldValueItem(info.value)
	local ultraBlack = isUltraValueItem(info.value)
	local highMagenta = isHighValueItem(info.value)

	if goldItem then
		entry.highlight.OutlineColor = CONFIG.GoldColor
		entry.highlight.OutlineTransparency = 0
		entry.highlight.FillColor = CONFIG.GoldColor
		entry.highlight.FillTransparency = 0.6

		entry.label.TextColor3 = CONFIG.GoldColor
		entry.label.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
		entry.label.BackgroundTransparency = tagBg(0.2)
		setBaseSize(entry, 150, 30)

		if entry.blackBox then
			entry.blackBox:Destroy()
			entry.blackBox = nil
		end

		if not entry.auraLight or not entry.auraLight.Parent then
			local light = Instance.new("PointLight")
			light.Name = "GoldAura_Light"
			light.Brightness = 4
			light.Range = 16
			light.Parent = part
			entry.auraLight = light
		end
		entry.auraLight.Color = CONFIG.GoldColor
	elseif ultraBlack then
		entry.highlight.OutlineColor = CONFIG.UltraBlackAuraColor
		entry.highlight.OutlineTransparency = 0
		entry.highlight.FillColor = CONFIG.UltraBlackAuraColor
		entry.highlight.FillTransparency = 0.35

		entry.label.TextColor3 = CONFIG.UltraBlackTagColor
		entry.label.BackgroundColor3 = CONFIG.UltraBlackAuraColor
		entry.label.BackgroundTransparency = tagBg(0.05)
		setBaseSize(entry, 125, 26)

		if not entry.blackBox or not entry.blackBox.Parent then
			local box = Instance.new("SelectionBox")
			box.Name = "UltraBlackAura_Box"
			box.Color3 = CONFIG.UltraBlackAuraColor
			box.SurfaceColor3 = CONFIG.UltraBlackAuraColor
			box.SurfaceTransparency = 0.55
			box.LineThickness = 0.08
			box.Adornee = part
			box.Parent = part
			entry.blackBox = box
		else
			entry.blackBox.Adornee = part
		end

		if entry.auraLight then
			entry.auraLight:Destroy()
			entry.auraLight = nil
		end
	elseif highMagenta then
		entry.highlight.OutlineColor = CONFIG.HighValueAuraColor
		entry.highlight.OutlineTransparency = 0
		entry.highlight.FillColor = CONFIG.HighValueAuraColor
		entry.highlight.FillTransparency = 0.72

		entry.label.TextColor3 = CONFIG.HighValueAuraColor
		entry.label.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
		entry.label.BackgroundTransparency = tagBg(0.35)
		setBaseSize(entry, 115, 24)

		if entry.blackBox then
			entry.blackBox:Destroy()
			entry.blackBox = nil
		end

		if not entry.auraLight or not entry.auraLight.Parent then
			local light = Instance.new("PointLight")
			light.Name = "HighValueAura_Light"
			light.Color = CONFIG.HighValueAuraColor
			light.Brightness = 4
			light.Range = 14
			light.Parent = part
			entry.auraLight = light
		end
	else
		local color = getColorByValue(info.value)
		entry.highlight.OutlineColor = color
		entry.highlight.OutlineTransparency = CONFIG.EspOutlineTransparency
		entry.highlight.FillTransparency = 1

		entry.label.TextColor3 = color
		entry.label.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
		entry.label.BackgroundTransparency = tagBg(0.4)
		setBaseSize(entry, 88, 20)

		if entry.blackBox then
			entry.blackBox:Destroy()
			entry.blackBox = nil
		end
		if entry.auraLight then
			entry.auraLight:Destroy()
			entry.auraLight = nil
		end
	end
end

local function applyOrUpdateItemEsp(info)
	if not info or not info.root or not info.part or not info.root.Parent then return end

	local goldItem = isGoldValueItem(info.value)
	local ultraBlack = isUltraValueItem(info.value)
	local highMagenta = isHighValueItem(info.value)
	local color = getColorByValue(info.value)

	local priceText = "$" .. tostring(info.value)
	if goldItem then
		priceText = ("$ " .. tostring(info.value) .. " $"):upper()
	elseif ultraBlack then
		priceText = "◆ $" .. tostring(info.value) .. " ◆"
	elseif highMagenta then
		priceText = "★ $" .. tostring(info.value) .. " ★"
	end

	local entry = trackedItems[info.root]
	if not entry then
		entry = createOutlineEsp(
			info.adornee,
			info.part,
			priceText,
			(not goldItem and ultraBlack) and CONFIG.UltraBlackTagColor or color,
			goldItem and 150 or (ultraBlack and 125 or (highMagenta and 115 or 88)),
			goldItem and 30 or (ultraBlack and 26 or (highMagenta and 24 or 20)),
			goldItem and 2.8 or (ultraBlack and 2.5 or (highMagenta and 2.3 or 1.9)),
			goldItem and 0.6 or (ultraBlack and 0.35 or (highMagenta and 0.72 or 1)),
			(not goldItem and ultraBlack) and CONFIG.UltraBlackAuraColor or color
		)
		if entry then
			entry.value = info.value
			trackedItems[info.root] = entry
			applyItemAuraEffects(entry, info)
		end
	else
		entry.label.Text = priceText
		entry.value = info.value
		entry.part = info.part
		entry.billboard.Adornee = info.part
		applyItemAuraEffects(entry, info)
	end
end

local function refreshTableVisibility(mapTable, myRootPos, ignoreDistance)
	local toRebuild = {}

	for key, entry in pairs(mapTable) do
		local part = entry.part
		local broken = not part or not part.Parent
			or not entry.highlight or not entry.highlight.Parent
			or not entry.billboard or not entry.billboard.Parent
		if broken or (typeof(key) == "Instance" and not key.Parent) then
			destroyEspEntry(entry)
			mapTable[key] = nil
			if mapTable == trackedMonsters and typeof(key) == "Instance" and key.Parent then
				table.insert(toRebuild, key)
			end
		else
			local visible = true
			if not ignoreDistance and myRootPos then
				visible = (myRootPos - part.Position).Magnitude <= CONFIG.EspMaxDistance
			end
			if entry.highlight.Enabled ~= visible then
				entry.highlight.Enabled = visible
				entry.billboard.Enabled = visible
				if entry.auraLight then
					entry.auraLight.Enabled = visible
				end
				if entry.blackBox then
					entry.blackBox.Visible = visible
				end
			end
		end
	end

	for _, rootObj in ipairs(toRebuild) do
		if state.espCreatures and not state.unloaded and rootObj.Parent then
			local info = inspectMonster(rootObj)
			if info then
				applyOrUpdateMonsterEsp(info)
			end
		end
	end
end

local function enforceHighlightBudget(myPos)
	local list = {}

	local function collect(mapTable, basePriority)
		for _, entry in pairs(mapTable) do
			local highlight = entry.highlight
			if highlight and highlight.Parent and highlight.Enabled then
				local priority = entry.isCreature and 3 or basePriority
				if entry.value then
					priority += math.min(entry.value / 100000, 0.9)
				end
				if myPos and entry.part and entry.part.Parent then
					priority -= (myPos - entry.part.Position).Magnitude / 1000000
				end
				table.insert(list, { entry = entry, priority = priority })
			end
		end
	end

	collect(trackedMonsters, 3)
	collect(trackedPlayers, 2)
	collect(trackedItems, 1)

	if #list <= CONFIG.MaxHighlights then return end

	table.sort(list, function(a, b) return a.priority > b.priority end)
	for i = CONFIG.MaxHighlights + 1, #list do
		list[i].entry.highlight.Enabled = false
	end
end

local function updateTagScales(mapTable, myPos)
	for _, entry in pairs(mapTable) do
		local part = entry.part
		local billboard = entry.billboard
		if part and part.Parent and billboard and billboard.Parent and entry.baseW and entry.baseH then
			local dist = (myPos - part.Position).Magnitude
			local scale = math.clamp(CONFIG.TagScaleRefDistance / math.max(dist, 1), CONFIG.TagMinScale, 1)
			billboard.Size = UDim2.new(0, math.floor(entry.baseW * scale + 0.5), 0, math.floor(entry.baseH * scale + 0.5))
		end
	end
end

local function initialScanAsync()
	if isScanning or not state.espEnabled or state.unloaded then return end
	isScanning = true

	refreshAllPlayersEsp()

	if not state.espLoot and not state.espCreatures then
		isScanning = false
		return
	end

	local candidates = {}
	local count = 0
	for _, desc in ipairs(Workspace:GetDescendants()) do
		if not state.espEnabled or state.unloaded then
			isScanning = false
			return
		end
		if desc:IsA("ProximityPrompt") or desc:IsA("Model") then
			table.insert(candidates, desc)
		end
		count += 1
		if count % 300 == 0 then
			task.wait()
		end
	end

	for i, obj in ipairs(candidates) do
		if not state.espEnabled or state.unloaded then
			isScanning = false
			return
		end

		if obj:IsA("Model") then
			if state.espCreatures then
				local monsterInfo = inspectMonster(obj)
				if monsterInfo then
					clearItemEsp(monsterInfo.root)
					applyOrUpdateMonsterEsp(monsterInfo)
				end
			end
		elseif obj:IsA("ProximityPrompt") then
			if state.espLoot then
				local itemInfo = inspectPromptItem(obj)
				if itemInfo and not trackedMonsters[itemInfo.root] then
					applyOrUpdateItemEsp(itemInfo)
				end
			end
		end

		if i % CONFIG.EspScanChunkSize == 0 then
			task.wait()
		end
	end

	refreshAllPlayersEsp()
	isScanning = false
end

local function clearAllEsp()
	for rootObj in pairs(trackedItems) do clearItemEsp(rootObj) end
	for rootObj in pairs(trackedMonsters) do clearMonsterEsp(rootObj) end
	for plr in pairs(trackedPlayers) do clearPlayerEsp(plr) end
end

local function setESP(enabled)
	if state.unloaded then return end
	state.espEnabled = enabled

	for key, conn in pairs(espConnections) do
		if conn then conn:Disconnect() end
		espConnections[key] = nil
	end

	if espScanThread then
		task.cancel(espScanThread)
		espScanThread = nil
	end

	if espVisThread then
		task.cancel(espVisThread)
		espVisThread = nil
	end

	if espScaleThread then
		task.cancel(espScaleThread)
		espScaleThread = nil
	end

	isScanning = false

	if enabled then
		if not state.espLoot then
			for rootObj in pairs(trackedItems) do clearItemEsp(rootObj) end
		end
		if not state.espCreatures then
			for rootObj in pairs(trackedMonsters) do clearMonsterEsp(rootObj) end
		end
		if not state.espPlayers then
			for plr in pairs(trackedPlayers) do clearPlayerEsp(plr) end
		end

		refreshAllPlayersEsp()
		espScanThread = task.spawn(initialScanAsync)

		local function bindPlayer(plr)
			if plr == localPlayer then return end
			espConnections["Char_" .. plr.UserId] = plr.CharacterAdded:Connect(function()
				task.delay(0.2, function()
					if state.espEnabled and not state.unloaded then
						updatePlayerEsp(plr)
					end
				end)
			end)
			espConnections["CharRem_" .. plr.UserId] = plr.CharacterRemoving:Connect(function()
				clearPlayerEsp(plr)
			end)
		end

		for _, plr in ipairs(Players:GetPlayers()) do
			bindPlayer(plr)
		end

		espConnections["_PlayerAdded"] = Players.PlayerAdded:Connect(function(plr)
			bindPlayer(plr)
		end)

		espConnections["_PlayerRemoving"] = Players.PlayerRemoving:Connect(function(plr)
			clearPlayerEsp(plr)
		end)

		espConnections["_LocalCharAdded"] = localPlayer.CharacterAdded:Connect(function()
			task.delay(0.3, function()
				if state.espEnabled and not state.unloaded then
					refreshAllPlayersEsp()
				end
			end)
		end)

		espConnections["_DescendantAdded"] = Workspace.DescendantAdded:Connect(function(desc)
			if not state.espEnabled or state.unloaded then return end
			if desc:IsA("ProximityPrompt") or desc:IsA("Model") then
				task.delay(0.25, function()
					if not state.espEnabled or state.unloaded or not desc.Parent then return end
					if desc:IsA("Model") then
						if Players:GetPlayerFromCharacter(desc) then
							refreshAllPlayersEsp()
							return
						end
						if state.espCreatures then
							local monsterInfo = inspectMonster(desc)
							if monsterInfo then
								clearItemEsp(monsterInfo.root)
								applyOrUpdateMonsterEsp(monsterInfo)
								return
							end
						end
					end
					if desc:IsA("ProximityPrompt") and state.espLoot then
						local itemInfo = inspectPromptItem(desc)
						if itemInfo and not trackedMonsters[itemInfo.root] then
							applyOrUpdateItemEsp(itemInfo)
						end
					end
				end)
			end
		end)

		espConnections["_DescendantRemoving"] = Workspace.DescendantRemoving:Connect(function(desc)
			if trackedItems[desc] then clearItemEsp(desc) end
			if trackedMonsters[desc] then clearMonsterEsp(desc) end
		end)

		espVisThread = task.spawn(function()
			while state.espEnabled and not state.unloaded do
				refreshAllPlayersEsp()
				local root = localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart")
				local myPos = root and root.Position or nil
				refreshTableVisibility(trackedItems, myPos, false)
				refreshTableVisibility(trackedMonsters, myPos, CONFIG.CreatureIgnoreDistance)
				refreshTableVisibility(trackedPlayers, myPos, true)
				enforceHighlightBudget(myPos)
				task.wait(0.75)
			end
		end)

		espScaleThread = task.spawn(function()
			while state.espEnabled and not state.unloaded do
				local root = localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart")
				if root then
					local myPos = root.Position
					updateTagScales(trackedItems, myPos)
					updateTagScales(trackedMonsters, myPos)
					updateTagScales(trackedPlayers, myPos)
				end
				task.wait(0.1)
			end
		end)
	else
		clearAllEsp()
	end
end

local function setEspCategory(key, value)
	if state.unloaded then return end
	state[key] = value
	setESP(state.espLoot or state.espPlayers or state.espCreatures)
end

-- ==========================================
-- AUTOMAÇÃO: COLETA RÁPIDA (ATÉ 4X) + AUTO-PEGAR PERTO
-- ==========================================
local FastPickup = {}
do
	local originalHold = {} -- [ProximityPrompt] = number
	local watcherConn = nil
	local autoThread = nil
	local activeHolding = {} -- [ProximityPrompt] = true

	local function getEffectiveMult()
		if not state.fastPickupEnabled or state.unloaded then
			return 1
		end
		return math.clamp(CONFIG.FastPickupMultiplier or 1, 1, 4)
	end

	local function applyToPrompt(prompt)
		if not prompt or not prompt:IsA("ProximityPrompt") then return end
		if originalHold[prompt] == nil then
			originalHold[prompt] = prompt.HoldDuration
		end
		local base = originalHold[prompt]
		if base <= 0 then
			prompt.HoldDuration = 0
			return
		end
		local mult = getEffectiveMult()
		prompt.HoldDuration = math.max(0.01, base / mult)
	end

	local function restorePrompt(prompt)
		if not prompt then return end
		local base = originalHold[prompt]
		if base ~= nil then
			pcall(function()
				if prompt.Parent then
					prompt.HoldDuration = base
				end
			end)
			originalHold[prompt] = nil
		end
	end

	local function refreshAllPrompts()
		for prompt, base in pairs(originalHold) do
			if not prompt or not prompt.Parent then
				originalHold[prompt] = nil
			else
				local mult = getEffectiveMult()
				prompt.HoldDuration = (base <= 0) and 0 or math.max(0.01, base / mult)
			end
		end

		if state.fastPickupEnabled and not state.unloaded then
			for _, desc in ipairs(Workspace:GetDescendants()) do
				if desc:IsA("ProximityPrompt") then
					applyToPrompt(desc)
				end
			end
		end
	end

	local function getPromptPos(prompt)
		local parent = prompt.Parent
		if not parent then return nil end
		if parent:IsA("BasePart") then
			return parent.Position
		elseif parent:IsA("Attachment") then
			return parent.WorldPosition
		elseif parent:IsA("Model") then
			local anchor = getAnchorPart(parent)
			return anchor and anchor.Position or nil
		end
		return nil
	end

	local function startAutoNearbyLoop()
		if autoThread then
			task.cancel(autoThread)
			autoThread = nil
		end

		autoThread = task.spawn(function()
			while state.autoPickupNearby and not state.unloaded do
				local root = localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart")
				if root then
					local myPos = root.Position
					local maxDist = CONFIG.AutoPickupRange or 14

					for prompt, _ in pairs(originalHold) do
						if not prompt or not prompt.Parent then
							originalHold[prompt] = nil
							activeHolding[prompt] = nil
						elseif prompt.Enabled then
							local pPos = getPromptPos(prompt)
							local dist = pPos and (pPos - myPos).Magnitude or math.huge
							local inRange = dist <= math.min(maxDist, prompt.MaxActivationDistance + 4)

							if inRange and not activeHolding[prompt] then
								activeHolding[prompt] = true
								pcall(function()
									prompt:InputHoldBegin()
								end)
							elseif not inRange and activeHolding[prompt] then
								activeHolding[prompt] = false
								pcall(function()
									prompt:InputHoldEnd()
								end)
							end
						elseif activeHolding[prompt] then
							activeHolding[prompt] = false
							pcall(function()
								prompt:InputHoldEnd()
							end)
						end
					end
				end
				task.wait(0.08)
			end

			for prompt, isH in pairs(activeHolding) do
				if isH and prompt and prompt.Parent then
					pcall(function() prompt:InputHoldEnd() end)
				end
				activeHolding[prompt] = nil
			end
		end)
	end

	local function ensureWatcher()
		if watcherConn then return end
		watcherConn = trackConn(Workspace.DescendantAdded:Connect(function(desc)
			if state.unloaded then return end
			if desc:IsA("ProximityPrompt") and state.fastPickupEnabled then
				task.defer(function()
					if state.fastPickupEnabled and not state.unloaded and desc.Parent then
						applyToPrompt(desc)
					end
				end)
			end
		end))
	end

	function FastPickup.setEnabled(enabled)
		if state.unloaded then return end
		state.fastPickupEnabled = enabled
		ensureWatcher()
		if enabled then
			refreshAllPrompts()
		else
			for prompt in pairs(originalHold) do
				restorePrompt(prompt)
			end
		end
	end

	function FastPickup.setMultiplier(mult)
		if state.unloaded then return end
		CONFIG.FastPickupMultiplier = math.clamp(mult or 1, 1, 4)
		if state.fastPickupEnabled then
			refreshAllPrompts()
		end
	end

	function FastPickup.setAutoNearby(enabled)
		if state.unloaded then return end
		state.autoPickupNearby = enabled
		if enabled then
			ensureWatcher()
			if not state.fastPickupEnabled then
				FastPickup.setEnabled(true)
			else
				refreshAllPrompts()
			end
			startAutoNearbyLoop()
		elseif autoThread then
			task.cancel(autoThread)
			autoThread = nil
		end
	end

	function FastPickup.cleanup()
		state.fastPickupEnabled = false
		state.autoPickupNearby = false
		if autoThread then
			task.cancel(autoThread)
			autoThread = nil
		end
		for prompt in pairs(originalHold) do
			restorePrompt(prompt)
		end
	end
end

-- ==========================================
-- AUTO-CLIQUE PERTO DE CRIATURA
-- ==========================================
local AutoClick = {}
do
	local vim = nil
	pcall(function() vim = game:GetService("VirtualInputManager") end)
	local thread = nil

	local function doClick()
		local char = localPlayer.Character
		local tool = char and char:FindFirstChildOfClass("Tool")
		if tool then
			pcall(function() tool:Activate() end)
		end

		if typeof(mouse1click) == "function" then
			pcall(mouse1click)
			return
		end

		if vim then
			local pos = UserInputService:GetMouseLocation()
			pcall(function()
				vim:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 0)
				vim:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 0)
			end)
		end
	end

	local function nearby()
		local root = localPlayer.Character and localPlayer.Character:FindFirstChild("HumanoidRootPart")
		if not root then return false end
		local limit = CONFIG.AutoClickDistance

		for _, entry in pairs(trackedMonsters) do
			if entry.part and entry.part.Parent and (entry.part.Position - root.Position).Magnitude <= limit then
				return true
			end
		end
		for _, entry in pairs(trackedPlayers) do
			if entry.isCreature and entry.part and entry.part.Parent
				and (entry.part.Position - root.Position).Magnitude <= limit then
				return true
			end
		end
		return false
	end

	function AutoClick.set(enabled)
		if state.unloaded then return end
		state.autoClickCreature = enabled

		if thread then
			task.cancel(thread)
			thread = nil
		end

		if enabled then
			thread = task.spawn(function()
				while state.autoClickCreature and not state.unloaded do
					if nearby() then
						doClick()
						task.wait(CONFIG.AutoClickInterval)
					else
						task.wait(0.1)
					end
				end
			end)
		end
	end
end

-- ==========================================
-- FULLBRIGHT
-- ==========================================
local function applyFullbrightNow()
	Lighting.GlobalShadows = false
	Lighting.Brightness = 2.5
	Lighting.ClockTime = 14
	Lighting.FogEnd = 1e6
	Lighting.FogStart = 1e6
	Lighting.Ambient = Color3.fromRGB(255, 255, 255)
	Lighting.OutdoorAmbient = Color3.fromRGB(255, 255, 255)

	for _, child in ipairs(Lighting:GetChildren()) do
		if child:IsA("Atmosphere") or child:IsA("ColorCorrectionEffect") or child:IsA("BloomEffect") or child:IsA("SunRaysEffect") then
			if child:GetAttribute("_FbPrevEnabled") == nil then
				child:SetAttribute("_FbPrevEnabled", child.Enabled)
			end
			child.Enabled = false
		end
	end
end

local function clearFullbrightConns()
	for _, conn in ipairs(fullbrightConns) do
		if conn then conn:Disconnect() end
	end
	table.clear(fullbrightConns)
end

local function restoreFullbright()
	clearFullbrightConns()
	if savedLighting then
		Lighting.GlobalShadows = savedLighting.GlobalShadows
		Lighting.Brightness = savedLighting.Brightness
		Lighting.ClockTime = savedLighting.ClockTime
		Lighting.FogEnd = savedLighting.FogEnd
		Lighting.FogStart = savedLighting.FogStart
		Lighting.Ambient = savedLighting.Ambient
		Lighting.OutdoorAmbient = savedLighting.OutdoorAmbient
		savedLighting = nil
	end

	for _, child in ipairs(Lighting:GetChildren()) do
		local prev = child:GetAttribute("_FbPrevEnabled")
		if prev ~= nil then
			child.Enabled = prev
			child:SetAttribute("_FbPrevEnabled", nil)
		end
	end
end

local function setFullbright(enabled)
	if state.unloaded then return end
	state.fullbrightEnabled = enabled

	clearFullbrightConns()

	if enabled then
		if not savedLighting then
			savedLighting = {
				GlobalShadows = Lighting.GlobalShadows,
				Brightness = Lighting.Brightness,
				ClockTime = Lighting.ClockTime,
				FogEnd = Lighting.FogEnd,
				FogStart = Lighting.FogStart,
				Ambient = Lighting.Ambient,
				OutdoorAmbient = Lighting.OutdoorAmbient
			}
		end

		applyFullbrightNow()

		table.insert(fullbrightConns, Lighting.Changed:Connect(function()
			if state.fullbrightEnabled and not state.unloaded then
				task.defer(applyFullbrightNow)
			end
		end))

		table.insert(fullbrightConns, Lighting.ChildAdded:Connect(function()
			if state.fullbrightEnabled and not state.unloaded then
				task.defer(applyFullbrightNow)
			end
		end))
	else
		restoreFullbright()
	end
end

-- ==========================================
-- DESLIGAR / DESCARREGAR SCRIPT COMPLETO
-- ==========================================
local function unloadScript()
	if state.unloaded then return end

	FastPickup.cleanup()
	AutoClick.set(false)
	state.espLoot = false
	state.espPlayers = false
	state.espCreatures = false
	setESP(false)
	setFullbright(false)

	state.unloaded = true

	for _, mapTable in ipairs({ trackedItems, trackedMonsters, trackedPlayers }) do
		for key, entry in pairs(mapTable) do
			destroyEspEntry(entry)
			mapTable[key] = nil
		end
	end

	for _, conn in ipairs(allConnections) do
		if conn then
			conn:Disconnect()
		end
	end
	table.clear(allConnections)

	if screenGui then
		screenGui:Destroy()
		screenGui = nil
	end
end

-- ==========================================
-- HUB (PAINEL COM BARRA LATERAL - TEMAS COM DEGRADÊ)
-- ==========================================
local THEME_ORDER = { "dark", "light", "aqua", "ruby", "purple", "blue" }

local THEMES = {
	dark = {
		Label = "Escuro",
		Bg = Color3.fromRGB(12, 12, 13),
		GradTop = Color3.fromRGB(30, 30, 32),
		GradBottom = Color3.fromRGB(10, 10, 11),
		Sidebar = Color3.fromRGB(13, 13, 14),
		Row = Color3.fromRGB(21, 21, 23),
		RowHover = Color3.fromRGB(34, 34, 37),
		SubRow = Color3.fromRGB(16, 16, 18),
		Accent = Color3.fromRGB(105, 105, 111),
		Accent2 = Color3.fromRGB(170, 170, 176),
		Text = Color3.fromRGB(236, 236, 238),
		SubText = Color3.fromRGB(128, 128, 134),
		On = Color3.fromRGB(165, 165, 171),
		Off = Color3.fromRGB(50, 50, 54),
		Danger = Color3.fromRGB(78, 78, 84),
		Stroke = Color3.fromRGB(255, 255, 255),
		StrokeAlpha = 0.9,
		Shadow = 0.3,
		TitleEnd = Color3.fromRGB(165, 165, 171),
	},
	light = {
		Label = "Claro",
		Bg = Color3.fromRGB(236, 236, 238),
		GradTop = Color3.fromRGB(250, 250, 250),
		GradBottom = Color3.fromRGB(222, 222, 225),
		Sidebar = Color3.fromRGB(228, 228, 231),
		Row = Color3.fromRGB(246, 246, 248),
		RowHover = Color3.fromRGB(226, 226, 230),
		SubRow = Color3.fromRGB(236, 236, 239),
		Accent = Color3.fromRGB(80, 80, 86),
		Accent2 = Color3.fromRGB(120, 120, 126),
		Text = Color3.fromRGB(24, 24, 26),
		SubText = Color3.fromRGB(105, 105, 110),
		On = Color3.fromRGB(70, 70, 76),
		Off = Color3.fromRGB(196, 196, 200),
		Danger = Color3.fromRGB(120, 120, 126),
		Stroke = Color3.fromRGB(20, 20, 22),
		StrokeAlpha = 0.88,
		Shadow = 0.62,
		TitleEnd = Color3.fromRGB(90, 90, 96),
	},
	aqua = {
		Label = "Verde Água",
		Bg = Color3.fromRGB(8, 22, 22),
		GradTop = Color3.fromRGB(18, 68, 66),
		GradBottom = Color3.fromRGB(6, 16, 17),
		Sidebar = Color3.fromRGB(9, 25, 25),
		Row = Color3.fromRGB(14, 38, 38),
		RowHover = Color3.fromRGB(22, 56, 56),
		SubRow = Color3.fromRGB(10, 28, 28),
		Accent = Color3.fromRGB(20, 184, 166),
		Accent2 = Color3.fromRGB(94, 234, 212),
		Text = Color3.fromRGB(232, 252, 250),
		SubText = Color3.fromRGB(125, 185, 180),
		On = Color3.fromRGB(45, 212, 191),
		Off = Color3.fromRGB(26, 58, 58),
		Danger = Color3.fromRGB(190, 55, 75),
		Stroke = Color3.fromRGB(94, 234, 212),
		StrokeAlpha = 0.82,
		Shadow = 0.3,
		TitleEnd = Color3.fromRGB(94, 234, 212),
	},
	ruby = {
		Label = "Rubi",
		Bg = Color3.fromRGB(22, 8, 12),
		GradTop = Color3.fromRGB(72, 16, 30),
		GradBottom = Color3.fromRGB(16, 6, 9),
		Sidebar = Color3.fromRGB(25, 9, 14),
		Row = Color3.fromRGB(38, 14, 21),
		RowHover = Color3.fromRGB(58, 20, 31),
		SubRow = Color3.fromRGB(28, 10, 16),
		Accent = Color3.fromRGB(225, 29, 72),
		Accent2 = Color3.fromRGB(251, 113, 133),
		Text = Color3.fromRGB(255, 236, 240),
		SubText = Color3.fromRGB(195, 130, 145),
		On = Color3.fromRGB(244, 63, 94),
		Off = Color3.fromRGB(60, 24, 34),
		Danger = Color3.fromRGB(160, 30, 55),
		Stroke = Color3.fromRGB(251, 113, 133),
		StrokeAlpha = 0.82,
		Shadow = 0.3,
		TitleEnd = Color3.fromRGB(251, 113, 133),
	},
	purple = {
		Label = "Roxo",
		Bg = Color3.fromRGB(16, 10, 26),
		GradTop = Color3.fromRGB(54, 24, 88),
		GradBottom = Color3.fromRGB(12, 7, 20),
		Sidebar = Color3.fromRGB(19, 12, 30),
		Row = Color3.fromRGB(29, 19, 46),
		RowHover = Color3.fromRGB(44, 28, 68),
		SubRow = Color3.fromRGB(21, 14, 34),
		Accent = Color3.fromRGB(147, 51, 234),
		Accent2 = Color3.fromRGB(192, 132, 252),
		Text = Color3.fromRGB(244, 236, 255),
		SubText = Color3.fromRGB(162, 136, 196),
		On = Color3.fromRGB(168, 85, 247),
		Off = Color3.fromRGB(46, 32, 68),
		Danger = Color3.fromRGB(190, 55, 85),
		Stroke = Color3.fromRGB(192, 132, 252),
		StrokeAlpha = 0.82,
		Shadow = 0.3,
		TitleEnd = Color3.fromRGB(192, 132, 252),
	},
	blue = {
		Label = "Azul",
		Bg = Color3.fromRGB(9, 15, 28),
		GradTop = Color3.fromRGB(20, 48, 92),
		GradBottom = Color3.fromRGB(7, 11, 22),
		Sidebar = Color3.fromRGB(11, 18, 33),
		Row = Color3.fromRGB(16, 28, 50),
		RowHover = Color3.fromRGB(24, 42, 74),
		SubRow = Color3.fromRGB(12, 21, 38),
		Accent = Color3.fromRGB(37, 99, 235),
		Accent2 = Color3.fromRGB(96, 165, 250),
		Text = Color3.fromRGB(235, 244, 255),
		SubText = Color3.fromRGB(132, 162, 206),
		On = Color3.fromRGB(59, 130, 246),
		Off = Color3.fromRGB(28, 46, 78),
		Danger = Color3.fromRGB(190, 55, 75),
		Stroke = Color3.fromRGB(96, 165, 250),
		StrokeAlpha = 0.82,
		Shadow = 0.3,
		TitleEnd = Color3.fromRGB(96, 165, 250),
	},
}

local THEME = {}
local currentTheme = "dark"

local function copyTheme(name)
	for key, value in pairs(THEMES[name]) do
		THEME[key] = value
	end
end
copyTheme("dark")

local FAST = TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local SMOOTH = TweenInfo.new(0.28, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
local THEME_TWEEN = TweenInfo.new(0.35, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local POP = TweenInfo.new(0.38, Enum.EasingStyle.Back, Enum.EasingDirection.Out)

local function tween(obj, info, props)
	local t = TweenService:Create(obj, info, props)
	t:Play()
	return t
end

local function create(class, props, children)
	local inst = Instance.new(class)
	for k, v in pairs(props or {}) do
		if k ~= "Parent" then
			inst[k] = v
		end
	end
	for _, child in ipairs(children or {}) do
		child.Parent = inst
	end
	if props and props.Parent then
		inst.Parent = props.Parent
	end
	return inst
end

local function corner(radius)
	return create("UICorner", { CornerRadius = UDim.new(0, radius) })
end

local function stroke(color, thickness, transparency)
	return create("UIStroke", {
		Color = color,
		Thickness = thickness or 1,
		Transparency = transparency or 0,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	})
end

local themeAppliers = {}

local function bind(inst, prop, source)
	local function getValue()
		if type(source) == "function" then
			return source()
		end
		return THEME[source]
	end

	inst[prop] = getValue()

	table.insert(themeAppliers, function(animate)
		local value = getValue()
		if animate then
			TweenService:Create(inst, THEME_TWEEN, { [prop] = value }):Play()
		else
			inst[prop] = value
		end
	end)
end

local function onTheme(fn)
	table.insert(themeAppliers, fn)
	fn(false)
end

local function applyTheme(name, animate)
	if not THEMES[name] then return end
	currentTheme = name
	copyTheme(name)
	for _, applier in ipairs(themeAppliers) do
		applier(animate)
	end
end

local function cycleTheme()
	local idx = table.find(THEME_ORDER, currentTheme) or 1
	local nextIdx = (idx % #THEME_ORDER) + 1
	applyTheme(THEME_ORDER[nextIdx], true)
end

local function softStroke(parent)
	local s = stroke(THEME.Stroke, 1, THEME.StrokeAlpha)
	s.Parent = parent
	bind(s, "Color", "Stroke")
	bind(s, "Transparency", "StrokeAlpha")
	return s
end

-- ==========================================
-- JANELA PRINCIPAL
-- ==========================================
local oldGui = playerGui:FindFirstChild("MiniLootHubGui")
if oldGui then
	oldGui:Destroy()
end

screenGui = create("ScreenGui", {
	Name = "MiniLootHubGui",
	ResetOnSpawn = false,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	Parent = playerGui,
})

local WIN_W = 600
local WIN_H = 330
local SIDEBAR_W = 145
local TOPBAR_H = 46
local BUBBLE_SIZE = 54
local minimized = false
local hiddenByKey = false
local welcomeActive = false

local mainFrame = create("Frame", {
	Name = "MainFrame",
	Size = UDim2.new(0, WIN_W, 0, WIN_H),
	Position = UDim2.new(0.5, -WIN_W / 2, 0.5, -WIN_H / 2),
	BackgroundTransparency = 1,
	Parent = screenGui,
})

local mainScale = create("UIScale", { Scale = 1, Parent = mainFrame })

local shadowImg = create("ImageLabel", {
	Name = "Shadow",
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.new(0.5, 0, 0.5, 4),
	Size = UDim2.new(1, 54, 1, 54),
	BackgroundTransparency = 1,
	Image = "rbxassetid://6014261993",
	ImageColor3 = Color3.new(0, 0, 0),
	ScaleType = Enum.ScaleType.Slice,
	SliceCenter = Rect.new(49, 49, 450, 450),
	ZIndex = 0,
	Parent = mainFrame,
})
bind(shadowImg, "ImageTransparency", "Shadow")

local panel = create("CanvasGroup", {
	Name = "Panel",
	Size = UDim2.new(1, 0, 1, 0),
	BorderSizePixel = 0,
	GroupTransparency = 0,
	ZIndex = 1,
	Parent = mainFrame,
}, { corner(5) })
bind(panel, "BackgroundColor3", "Bg")

local glowGradient = create("UIGradient", { Rotation = 90 })
create("Frame", {
	Name = "Glow",
	Size = UDim2.new(1, 0, 1, 0),
	BackgroundColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	ZIndex = 1,
	Parent = panel,
}, { glowGradient })
onTheme(function()
	glowGradient.Color = ColorSequence.new(THEME.GradTop, THEME.GradBottom)
end)

local borderStroke = stroke(THEME.Accent, 1.5, 0.55)
create("Frame", {
	Name = "Border",
	Size = UDim2.new(1, 0, 1, 0),
	BackgroundTransparency = 1,
	ZIndex = 10,
	Parent = mainFrame,
}, {
	corner(5),
	borderStroke,
})
bind(borderStroke, "Color", "Accent")

-- ==========================================
-- BARRA LATERAL
-- ==========================================
local sidebar = create("Frame", {
	Name = "Sidebar",
	Size = UDim2.new(0, SIDEBAR_W, 1, 0),
	BorderSizePixel = 0,
	ZIndex = 2,
	Parent = panel,
})
bind(sidebar, "BackgroundColor3", "Sidebar")

local sideDivider = create("Frame", {
	Size = UDim2.new(0, 1, 1, 0),
	Position = UDim2.new(1, -1, 0, 0),
	BorderSizePixel = 0,
	Parent = sidebar,
})
bind(sideDivider, "BackgroundColor3", "Stroke")
bind(sideDivider, "BackgroundTransparency", "StrokeAlpha")

local logoArea = create("Frame", {
	Name = "LogoArea",
	Size = UDim2.new(1, 0, 0, 58),
	BackgroundTransparency = 1,
	Parent = sidebar,
})

local badgeGradient = create("UIGradient", { Rotation = 45 })
local badge = create("Frame", {
	Name = "Badge",
	Size = UDim2.new(0, 28, 0, 28),
	Position = UDim2.new(0, 12, 0, 15),
	BackgroundColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	Parent = logoArea,
}, { corner(4), badgeGradient })
onTheme(function()
	badgeGradient.Color = ColorSequence.new(THEME.Accent, THEME.Accent2)
end)
create("Frame", {
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.new(0.5, 0, 0.5, 0),
	Size = UDim2.new(0, 10, 0, 10),
	Rotation = 45,
	BackgroundColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	Parent = badge,
}, { corner(1) })

local titleGradient = create("UIGradient", {})
create("TextLabel", {
	Name = "Title",
	Size = UDim2.new(1, -54, 0, 18),
	Position = UDim2.new(0, 48, 0, 13),
	BackgroundTransparency = 1,
	Text = CONFIG.HubTitle:upper(),
	TextColor3 = Color3.new(1, 1, 1),
	TextSize = CONFIG.TitleSize,
	Font = CONFIG.TitleFont,
	TextXAlignment = Enum.TextXAlignment.Left,
	Parent = logoArea,
}, { titleGradient })
onTheme(function()
	titleGradient.Color = ColorSequence.new(THEME.Text, THEME.TitleEnd)
end)

local subtitle = create("TextLabel", {
	Size = UDim2.new(1, -54, 0, 12),
	Position = UDim2.new(0, 48, 0, 31),
	BackgroundTransparency = 1,
	Text = CONFIG.HubSubtitle,
	TextSize = 10,
	Font = Enum.Font.Gotham,
	TextXAlignment = Enum.TextXAlignment.Left,
	Parent = logoArea,
})
bind(subtitle, "TextColor3", "SubText")

local sideFooter = create("TextLabel", {
	Size = UDim2.new(1, -24, 0, 24),
	Position = UDim2.new(0, 12, 1, -32),
	BackgroundTransparency = 1,
	Text = CONFIG.HubVersion .. "\n" .. CONFIG.ToggleKey.Name .. " = ocultar",
	TextSize = 9,
	Font = Enum.Font.Gotham,
	TextXAlignment = Enum.TextXAlignment.Left,
	TextYAlignment = Enum.TextYAlignment.Bottom,
	Parent = sidebar,
})
bind(sideFooter, "TextColor3", "SubText")

local navList = create("Frame", {
	Name = "NavList",
	Size = UDim2.new(1, 0, 1, -100),
	Position = UDim2.new(0, 0, 0, 62),
	BackgroundTransparency = 1,
	Parent = sidebar,
}, {
	create("UIPadding", {
		PaddingLeft = UDim.new(0, 10),
		PaddingRight = UDim.new(0, 10),
	}),
	create("UIListLayout", {
		FillDirection = Enum.FillDirection.Vertical,
		Padding = UDim.new(0, 4),
		SortOrder = Enum.SortOrder.LayoutOrder,
	}),
})

-- ==========================================
-- BARRA DO TOPO + ÁREA DE CONTEÚDO
-- ==========================================
local topbar = create("Frame", {
	Name = "Topbar",
	Size = UDim2.new(1, -SIDEBAR_W, 0, TOPBAR_H),
	Position = UDim2.new(0, SIDEBAR_W, 0, 0),
	BackgroundTransparency = 1,
	ZIndex = 2,
	Parent = panel,
})

local pageTitle = create("TextLabel", {
	Size = UDim2.new(1, -180, 0, 24),
	Position = UDim2.new(0, 14, 0, 11),
	BackgroundTransparency = 1,
	Text = "Home",
	TextSize = 16,
	Font = Enum.Font.GothamBold,
	TextXAlignment = Enum.TextXAlignment.Left,
	Parent = topbar,
})
bind(pageTitle, "TextColor3", "Text")

local topDivider = create("Frame", {
	Size = UDim2.new(1, -20, 0, 1),
	Position = UDim2.new(0, 10, 1, -1),
	BorderSizePixel = 0,
	Parent = topbar,
})
bind(topDivider, "BackgroundColor3", "Stroke")
bind(topDivider, "BackgroundTransparency", "StrokeAlpha")

local function makeTopButton(text, xOffset, width, hoverKey, textSize)
	local btn = create("TextButton", {
		Size = UDim2.new(0, width, 0, 26),
		Position = UDim2.new(1, xOffset, 0, 10),
		BorderSizePixel = 0,
		Text = text,
		TextSize = textSize or 12,
		Font = Enum.Font.GothamBold,
		AutoButtonColor = false,
		Parent = topbar,
	}, { corner(3) })
	bind(btn, "BackgroundColor3", "Row")
	bind(btn, "TextColor3", "Text")
	softStroke(btn)

	trackConn(btn.MouseEnter:Connect(function()
		tween(btn, FAST, { BackgroundColor3 = THEME[hoverKey] })
	end))
	trackConn(btn.MouseLeave:Connect(function()
		tween(btn, FAST, { BackgroundColor3 = THEME.Row })
	end))
	return btn
end

local closeBtn = makeTopButton("×", -36, 26, "Danger", 16)
local minBtn = makeTopButton("–", -68, 26, "RowHover", 16)
local themesBtn = makeTopButton("Themes", -148, 72, "RowHover", 11)

local content = create("Frame", {
	Name = "Content",
	Size = UDim2.new(1, -SIDEBAR_W, 1, -TOPBAR_H),
	Position = UDim2.new(0, SIDEBAR_W, 0, TOPBAR_H),
	BackgroundTransparency = 1,
	ClipsDescendants = true,
	ZIndex = 2,
	Parent = panel,
})

local pages = {}
local function makePage(key)
	local page = create("ScrollingFrame", {
		Name = key .. "Page",
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 3,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y,
		Visible = false,
		Parent = content,
	}, {
		create("UIPadding", {
			PaddingTop = UDim.new(0, 10),
			PaddingBottom = UDim.new(0, 12),
			PaddingLeft = UDim.new(0, 12),
			PaddingRight = UDim.new(0, 14),
		}),
		create("UIListLayout", {
			FillDirection = Enum.FillDirection.Vertical,
			HorizontalAlignment = Enum.HorizontalAlignment.Center,
			Padding = UDim.new(0, 8),
			SortOrder = Enum.SortOrder.LayoutOrder,
		}),
	})
	bind(page, "ScrollBarImageColor3", "Accent")
	pages[key] = page
	return page
end

local TABS = {
	{ key = "home", label = "Home" },
	{ key = "esp", label = "ESP" },
	{ key = "automation", label = "Automação" },
	{ key = "visual", label = "Visual" },
	{ key = "settings", label = "Config" },
}

local homePage = makePage("home")
local espPage = makePage("esp")
local automationPage = makePage("automation")
local visualPage = makePage("visual")
local settingsPage = makePage("settings")

-- ==========================================
-- ÍCONES DAS ABAS (desenhados com Frames)
-- ==========================================
local ICON_GLOW = {
	esp = Color3.fromRGB(0, 220, 255),        -- olho: ciano
	automation = Color3.fromRGB(80, 240, 160), -- raio: verde-água brilhante
	visual = Color3.fromRGB(255, 205, 70),     -- sol: dourado
}

local function iconActive(key)
	if key == "esp" then return state.espEnabled end
	if key == "automation" then return state.fastPickupEnabled or state.autoPickupNearby or state.autoClickCreature end
	if key == "visual" then return state.fullbrightEnabled end
	return false
end

local ICON = 18
local function makeIcon(parent, kind, opts)
	opts = opts or {}
	local size = opts.size or ICON
	local s = size / ICON
	local C = ICON / 2

	local holder = create("Frame", {
		Size = UDim2.new(0, size, 0, size),
		AnchorPoint = opts.anchor or Vector2.new(0, 0.5),
		Position = opts.position or UDim2.new(0, 12, 0.5, 0),
		BackgroundTransparency = 1,
		Parent = parent,
	})
	local parts = {}

	local glowParts = {}
	local glowColor = ICON_GLOW[kind]
	local GLOW_LAYERS = { { 1.2, 0.5 }, { 2.6, 0.78 }, { 4.4, 0.92 } }

	local function round(n)
		return math.floor(n + 0.5)
	end

	local function radiusOf(r)
		return r == 100 and 100 or math.max(1, r * s)
	end

	local function addGlowLayers(f, rotation, radius, baseThickness, gscale)
		if not glowColor then return end
		for _, layer in ipairs(GLOW_LAYERS) do
			local g = create("Frame", {
				AnchorPoint = Vector2.new(0.5, 0.5),
				Position = f.Position,
				Size = f.Size,
				Rotation = rotation or 0,
				BackgroundTransparency = 1,
				BorderSizePixel = 0,
				ZIndex = 0,
				Parent = holder,
			})
			if radius then corner(radiusOf(radius)).Parent = g end
			local gs = stroke(glowColor, (baseThickness + layer[1] * gscale) * s, 1)
			gs.Parent = g
			table.insert(glowParts, { inst = gs, prop = "Transparency", base = layer[2] })
		end
	end

	local function addFill(cx, cy, w, h, radius, rotation, gscale)
		local f = create("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5),
			Position = UDim2.new(0, round(cx * s), 0, round(cy * s)),
			Size = UDim2.new(0, w * s, 0, h * s),
			Rotation = rotation or 0,
			BorderSizePixel = 0,
			Parent = holder,
		})
		if radius then corner(radiusOf(radius)).Parent = f end
		table.insert(parts, { inst = f, prop = "BackgroundColor3" })
		addGlowLayers(f, rotation, radius, 0, gscale or 1)
		return f
	end

	local function addRing(cx, cy, w, h, thickness, radius)
		local f = create("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5),
			Position = UDim2.new(0, round(cx * s), 0, round(cy * s)),
			Size = UDim2.new(0, w * s, 0, h * s),
			BackgroundTransparency = 1,
			BorderSizePixel = 0,
			Parent = holder,
		})
		if radius then corner(radiusOf(radius)).Parent = f end
		local st = stroke(THEME.SubText, thickness * s)
		st.Parent = f
		table.insert(parts, { inst = st, prop = "Color" })
		addGlowLayers(f, 0, radius, thickness, 1)
		return f
	end

	local function addRadial(count, radius, w, h)
		for i = 0, count - 1 do
			local deg = i * (360 / count)
			local a = math.rad(deg)
			addFill(C + radius * math.sin(a), C - radius * math.cos(a), w, h, 1, deg)
		end
	end

	if kind == "home" then
		addFill(C, 7, 8, 8, 1, 45)
		addFill(C, 11.5, 10, 7, 1)
	elseif kind == "esp" then
		addRing(C, C, 16, 10, 1.6, 100)
		addFill(C, C, 4, 4, 100, 0, 0.5)
	elseif kind == "automation" then
		-- raio estilizado com duas barras inclinadas + núcleo
		addFill(C - 1.5, C - 2.5, 3, 7, 1, 24)
		addFill(C + 1.5, C + 2.5, 3, 7, 1, 24)
		addFill(C, C, 4, 3, 1, -18, 0.6)
	elseif kind == "visual" then
		addFill(C, C, 6, 6, 100)
		addRadial(8, 6.5, 2, 3)
	elseif kind == "settings" then
		addRing(C, C, 10, 10, 2, 100)
		addRadial(8, 6.5, 3, 3)
	end

	return parts, glowParts
end

-- ==========================================
-- NAVEGAÇÃO (ABAS DA BARRA LATERAL)
-- ==========================================
local navButtons = {}
local currentTab = "home"

local function refreshNav(animate)
	local info = animate and FAST or TweenInfo.new(0)
	for key, nb in pairs(navButtons) do
		local sel = (key == currentTab)
		tween(nb.btn, info, {
			BackgroundTransparency = sel and 0 or 1,
			BackgroundColor3 = THEME.Row,
		})
		tween(nb.stroke, info, { Transparency = sel and 0.4 or 1, Color = THEME.Accent })
		tween(nb.text, info, { TextColor3 = sel and THEME.Text or THEME.SubText })
		local active = iconActive(key)
		local iconColor = active and ICON_GLOW[key]:Lerp(Color3.new(1, 1, 1), 0.45)
			or (sel and THEME.Text or THEME.SubText)
		for _, part in ipairs(nb.iconParts) do
			tween(part.inst, info, { [part.prop] = iconColor })
		end
		if nb.glow then
			for _, g in ipairs(nb.glow) do
				tween(g.inst, info, { [g.prop] = active and g.base or 1 })
			end
		end
	end
end

local function selectTab(key)
	if not pages[key] then return end
	currentTab = key
	for k, page in pairs(pages) do
		page.Visible = (k == key)
	end
	for _, tab in ipairs(TABS) do
		if tab.key == key then
			pageTitle.Text = tab.label
		end
	end
	refreshNav(true)
end

for i, tab in ipairs(TABS) do
	local btn = create("TextButton", {
		Name = tab.key .. "Nav",
		LayoutOrder = i,
		Size = UDim2.new(1, 0, 0, 32),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		Text = "",
		AutoButtonColor = false,
		Parent = navList,
	}, { corner(3) })
	local btnStroke = stroke(THEME.Accent, 1, 1)
	btnStroke.Parent = btn

	local iconParts, iconGlow = makeIcon(btn, tab.key)

	local text = create("TextLabel", {
		Size = UDim2.new(1, -40, 1, 0),
		Position = UDim2.new(0, 34, 0, 0),
		BackgroundTransparency = 1,
		Text = tab.label,
		TextSize = 12,
		Font = Enum.Font.GothamSemibold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = btn,
	})

	navButtons[tab.key] = { btn = btn, stroke = btnStroke, text = text, iconParts = iconParts, glow = iconGlow }

	trackConn(btn.MouseEnter:Connect(function()
		if currentTab ~= tab.key then
			tween(btn, FAST, { BackgroundTransparency = 0.5, BackgroundColor3 = THEME.RowHover })
		end
	end))
	trackConn(btn.MouseLeave:Connect(function()
		refreshNav(true)
	end))
	trackConn(btn.MouseButton1Click:Connect(function()
		selectTab(tab.key)
	end))
end
onTheme(refreshNav)

-- ==========================================
-- COMPONENTES (cards, interruptores, botões...)
-- ==========================================
local function makeCard(parent, order, height, name)
	local card = create("Frame", {
		Name = name or "Card",
		LayoutOrder = order,
		Size = UDim2.new(1, 0, 0, height),
		BorderSizePixel = 0,
		Parent = parent,
	}, { corner(4) })
	bind(card, "BackgroundColor3", "Row")
	softStroke(card)
	return card
end

local function makeToggleRow(parent, order, title, desc, getFn, setFn)
	local h = desc and 50 or 38
	local row = makeCard(parent, order, h, title .. "Row")

	local titleLabel = create("TextLabel", {
		Size = UDim2.new(1, -80, 0, 18),
		Position = UDim2.new(0, 14, 0, desc and 8 or (h - 18) / 2),
		BackgroundTransparency = 1,
		Text = title,
		TextSize = 13,
		Font = Enum.Font.GothamSemibold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = row,
	})
	bind(titleLabel, "TextColor3", "Text")

	if desc then
		local descLabel = create("TextLabel", {
			Size = UDim2.new(1, -80, 0, 14),
			Position = UDim2.new(0, 14, 0, 27),
			BackgroundTransparency = 1,
			Text = desc,
			TextSize = 10,
			Font = Enum.Font.Gotham,
			TextXAlignment = Enum.TextXAlignment.Left,
			Parent = row,
		})
		bind(descLabel, "TextColor3", "SubText")
	end

	local pill = create("Frame", {
		Size = UDim2.new(0, 40, 0, 20),
		Position = UDim2.new(1, -54, 0.5, -10),
		BorderSizePixel = 0,
		Parent = row,
	}, { corner(100) })
	bind(pill, "BackgroundColor3", function()
		return getFn() and THEME.On or THEME.Off
	end)

	local knob = create("Frame", {
		Size = UDim2.new(0, 14, 0, 14),
		Position = UDim2.new(0, 3, 0.5, -7),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		Parent = pill,
	}, { corner(100) })

	local clicker = create("TextButton", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		Text = "",
		Parent = row,
	})

	local function refreshVisual(animate)
		local active = getFn()
		local info = animate and SMOOTH or TweenInfo.new(0)
		tween(pill, info, { BackgroundColor3 = active and THEME.On or THEME.Off })
		tween(knob, info, { Position = active and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7) })
	end
	refreshVisual(false)

	trackConn(clicker.MouseEnter:Connect(function()
		tween(row, FAST, { BackgroundColor3 = THEME.RowHover })
	end))
	trackConn(clicker.MouseLeave:Connect(function()
		tween(row, FAST, { BackgroundColor3 = THEME.Row })
	end))
	trackConn(clicker.MouseButton1Click:Connect(function()
		setFn(not getFn())
		refreshVisual(true)
	end))

	return refreshVisual
end

local function makeButtonRow(parent, order, title, callback)
	local row = makeCard(parent, order, 38, title .. "Row")

	local label = create("TextLabel", {
		Size = UDim2.new(1, -50, 1, 0),
		Position = UDim2.new(0, 14, 0, 0),
		BackgroundTransparency = 1,
		Text = title,
		TextSize = 13,
		Font = Enum.Font.GothamSemibold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = row,
	})
	bind(label, "TextColor3", "Text")

	local arrow = create("TextLabel", {
		Size = UDim2.new(0, 20, 1, 0),
		Position = UDim2.new(1, -32, 0, 0),
		BackgroundTransparency = 1,
		Text = "›",
		TextSize = 18,
		Font = Enum.Font.GothamBold,
		Parent = row,
	})
	bind(arrow, "TextColor3", "SubText")

	local clicker = create("TextButton", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		Text = "",
		Parent = row,
	})
	trackConn(clicker.MouseEnter:Connect(function()
		tween(row, FAST, { BackgroundColor3 = THEME.RowHover })
	end))
	trackConn(clicker.MouseLeave:Connect(function()
		tween(row, FAST, { BackgroundColor3 = THEME.Row })
	end))
	trackConn(clicker.MouseButton1Click:Connect(callback))
end

local function makeSegmentedRow(parent, order, title, options, getFn, setFn)
	local count = #options
	local row = makeCard(parent, order, 44, title .. "Row")

	local label = create("TextLabel", {
		Size = UDim2.new(0, 130, 1, 0),
		Position = UDim2.new(0, 14, 0, 0),
		BackgroundTransparency = 1,
		Text = title,
		TextSize = 13,
		Font = Enum.Font.GothamSemibold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = row,
	})
	bind(label, "TextColor3", "Text")

	local track = create("Frame", {
		Size = UDim2.new(0, 170, 0, 26),
		Position = UDim2.new(1, -182, 0.5, -13),
		BorderSizePixel = 0,
		Parent = row,
	}, { corner(3) })
	bind(track, "BackgroundColor3", "SubRow")

	local indicator = create("Frame", {
		Size = UDim2.new(1 / count, -4, 1, -4),
		Position = UDim2.new(0, 2, 0, 2),
		BorderSizePixel = 0,
		ZIndex = 2,
		Parent = track,
	}, { corner(2) })
	bind(indicator, "BackgroundColor3", "Accent")

	local labels = {}

	local function refresh(animate)
		local selected = getFn()
		local index = 1
		for i, option in ipairs(options) do
			if option.key == selected then
				index = i
			end
		end
		local info = animate and SMOOTH or TweenInfo.new(0)
		tween(indicator, info, { Position = UDim2.new((index - 1) / count, 2, 0, 2) })
		for key, btn in pairs(labels) do
			tween(btn, info, { TextColor3 = (key == selected) and Color3.new(1, 1, 1) or THEME.SubText })
		end
	end

	for i, option in ipairs(options) do
		local btn = create("TextButton", {
			Size = UDim2.new(1 / count, 0, 1, 0),
			Position = UDim2.new((i - 1) / count, 0, 0, 0),
			BackgroundTransparency = 1,
			Text = option.label,
			TextSize = 11,
			Font = Enum.Font.GothamBold,
			AutoButtonColor = false,
			ZIndex = 3,
			Parent = track,
		})
		labels[option.key] = btn
		trackConn(btn.MouseButton1Click:Connect(function()
			setFn(option.key)
			refresh(true)
		end))
	end

	refresh(false)
	onTheme(function(animate)
		refresh(animate)
	end)
end

local function makeThemeGridRow(parent, order, title, themeKeys, getFn, setFn)
	local cols = 3
	local rows = math.ceil(#themeKeys / cols)
	local gridH = rows * 28 + (rows - 1) * 6
	local totalH = 34 + gridH + 12

	local card = makeCard(parent, order, totalH, "ThemeGridRow")

	local label = create("TextLabel", {
		Size = UDim2.new(0.5, 0, 0, 18),
		Position = UDim2.new(0, 14, 0, 9),
		BackgroundTransparency = 1,
		Text = title,
		TextSize = 13,
		Font = Enum.Font.GothamSemibold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = card,
	})
	bind(label, "TextColor3", "Text")

	local activeLabel = create("TextLabel", {
		Size = UDim2.new(0.5, -14, 0, 18),
		Position = UDim2.new(0.5, 0, 0, 9),
		BackgroundTransparency = 1,
		Text = "",
		TextSize = 11,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Right,
		Parent = card,
	})
	bind(activeLabel, "TextColor3", "Accent2")

	local grid = create("Frame", {
		Size = UDim2.new(1, -28, 0, gridH),
		Position = UDim2.new(0, 14, 0, 34),
		BackgroundTransparency = 1,
		Parent = card,
	}, {
		create("UIGridLayout", {
			CellSize = UDim2.new(1 / cols, -4, 0, 28),
			CellPadding = UDim2.new(0, 6, 0, 6),
			SortOrder = Enum.SortOrder.LayoutOrder,
		}),
	})

	local buttons = {}

	local function refresh(animate)
		local selected = getFn()
		local info = animate and FAST or TweenInfo.new(0)
		activeLabel.Text = THEMES[selected] and THEMES[selected].Label or selected

		for key, item in pairs(buttons) do
			local isSel = (key == selected)
			tween(item.btn, info, {
				BackgroundColor3 = isSel and THEME.Accent or THEME.SubRow,
			})
			tween(item.stroke, info, {
				Color = isSel and THEME.Accent2 or THEME.Stroke,
				Transparency = isSel and 0.2 or THEME.StrokeAlpha,
			})
			tween(item.text, info, {
				TextColor3 = isSel and Color3.new(1, 1, 1) or THEME.Text,
			})
		end
	end

	for i, key in ipairs(themeKeys) do
		local tData = THEMES[key]
		if tData then
			local btn = create("TextButton", {
				LayoutOrder = i,
				BorderSizePixel = 0,
				Text = "",
				AutoButtonColor = false,
				Parent = grid,
			}, { corner(4) })

			local btnStroke = stroke(THEME.Stroke, 1, THEME.StrokeAlpha)
			btnStroke.Parent = btn

			local swatch = create("Frame", {
				Size = UDim2.new(0, 12, 0, 12),
				Position = UDim2.new(0, 8, 0.5, -6),
				BackgroundColor3 = Color3.new(1, 1, 1),
				BorderSizePixel = 0,
				Parent = btn,
			}, {
				corner(100),
				create("UIGradient", {
					Rotation = 45,
					Color = ColorSequence.new(tData.Accent, tData.Accent2),
				}),
			})

			local txt = create("TextLabel", {
				Size = UDim2.new(1, -26, 1, 0),
				Position = UDim2.new(0, 24, 0, 0),
				BackgroundTransparency = 1,
				Text = tData.Label,
				TextSize = 11,
				Font = Enum.Font.GothamBold,
				TextXAlignment = Enum.TextXAlignment.Left,
				Parent = btn,
			})

			buttons[key] = { btn = btn, stroke = btnStroke, text = txt, swatch = swatch }

			trackConn(btn.MouseEnter:Connect(function()
				if getFn() ~= key then
					tween(btn, FAST, { BackgroundColor3 = THEME.RowHover })
				end
			end))
			trackConn(btn.MouseLeave:Connect(function()
				refresh(true)
			end))
			trackConn(btn.MouseButton1Click:Connect(function()
				setFn(key)
				refresh(true)
			end))
		end
	end

	refresh(false)
	onTheme(function(animate)
		refresh(animate)
	end)
end

local function makeSliderRow(parent, order, title, minV, maxV, getValue, setValue)
	local row = makeCard(parent, order, 58, "SliderRow")

	local titleLabel = create("TextLabel", {
		Size = UDim2.new(0.5, 0, 0, 18),
		Position = UDim2.new(0, 14, 0, 9),
		BackgroundTransparency = 1,
		Text = title,
		TextSize = 13,
		Font = Enum.Font.GothamSemibold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = row,
	})
	bind(titleLabel, "TextColor3", "Text")

	local valueLabel = create("TextLabel", {
		Size = UDim2.new(0.5, -14, 0, 18),
		Position = UDim2.new(0.5, 0, 0, 9),
		BackgroundTransparency = 1,
		Text = "",
		TextSize = 12,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Right,
		Parent = row,
	})
	bind(valueLabel, "TextColor3", "Accent2")

	local track = create("Frame", {
		Size = UDim2.new(1, -28, 0, 6),
		Position = UDim2.new(0, 14, 0, 40),
		BorderSizePixel = 0,
		Parent = row,
	}, { corner(1) })
	bind(track, "BackgroundColor3", "Off")

	local fillGradient = create("UIGradient", {})
	local fill = create("Frame", {
		Size = UDim2.new(0, 0, 1, 0),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		Parent = track,
	}, { corner(1), fillGradient })
	onTheme(function()
		fillGradient.Color = ColorSequence.new(THEME.Accent, THEME.Accent2)
	end)

	local knobStroke = stroke(THEME.Accent, 2, 0)
	local knob = create("Frame", {
		Size = UDim2.new(0, 12, 0, 12),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, 0, 0.5, 0),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		ZIndex = 2,
		Parent = track,
	}, { corner(2), knobStroke })
	bind(knobStroke, "Color", "Accent")

	local function applyRel(rel)
		rel = math.clamp(rel, 0, 1)
		fill.Size = UDim2.new(rel, 0, 1, 0)
		knob.Position = UDim2.new(rel, 0, 0.5, 0)
		local value = math.floor(minV + (maxV - minV) * rel + 0.5)
		valueLabel.Text = value .. " studs"
		return value
	end

	applyRel((getValue() - minV) / (maxV - minV))

	local sliding = false
	local function updateFromX(x)
		local rel = (x - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1)
		setValue(applyRel(rel))
	end

	local hit = create("TextButton", {
		Size = UDim2.new(1, 0, 0, 26),
		Position = UDim2.new(0, 0, 0.5, -13),
		BackgroundTransparency = 1,
		Text = "",
		Parent = track,
	})

	trackConn(hit.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			sliding = true
			updateFromX(input.Position.X)
		end
	end))

	trackConn(UserInputService.InputChanged:Connect(function(input)
		if sliding and not state.unloaded
			and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			updateFromX(input.Position.X)
		end
	end))

	trackConn(UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			sliding = false
		end
	end))
end

local function makeStatsRow(parent, order)
	local row = makeCard(parent, order, 50, "StatsRow")

	local cells = {}
	local names = { "Itens", "Criaturas", "Jogadores" }

	for i, name in ipairs(names) do
		local cell = create("Frame", {
			Size = UDim2.new(1 / 3, 0, 1, 0),
			Position = UDim2.new((i - 1) / 3, 0, 0, 0),
			BackgroundTransparency = 1,
			Parent = row,
		})
		local number = create("TextLabel", {
			Size = UDim2.new(1, 0, 0, 22),
			Position = UDim2.new(0, 0, 0, 7),
			BackgroundTransparency = 1,
			Text = "0",
			TextSize = 18,
			Font = Enum.Font.GothamBold,
			Parent = cell,
		})
		bind(number, "TextColor3", "Text")
		local nameLabel = create("TextLabel", {
			Size = UDim2.new(1, 0, 0, 12),
			Position = UDim2.new(0, 0, 0, 30),
			BackgroundTransparency = 1,
			Text = name,
			TextSize = 10,
			Font = Enum.Font.Gotham,
			Parent = cell,
		})
		bind(nameLabel, "TextColor3", "SubText")
		cells[i] = number
	end

	task.spawn(function()
		while not state.unloaded do
			local function count(t)
				local n = 0
				for _ in pairs(t) do n += 1 end
				return n
			end
			if cells[1] and cells[1].Parent then
				cells[1].Text = tostring(count(trackedItems))
				cells[2].Text = tostring(count(trackedMonsters))
				cells[3].Text = tostring(count(trackedPlayers))
			end
			task.wait(0.5)
		end
	end)
end

local function makeActionButton(parent, order, labelText, colorKey, callback)
	local btn = create("TextButton", {
		Name = "ActionBtn",
		LayoutOrder = order,
		Size = UDim2.new(1, 0, 0, 36),
		BorderSizePixel = 0,
		Text = labelText,
		TextColor3 = Color3.new(1, 1, 1),
		TextSize = 12,
		Font = Enum.Font.GothamBold,
		AutoButtonColor = false,
		Parent = parent,
	}, { corner(4) })
	bind(btn, "BackgroundColor3", colorKey)

	trackConn(btn.MouseEnter:Connect(function()
		tween(btn, FAST, { BackgroundColor3 = THEME[colorKey]:Lerp(Color3.new(1, 1, 1), 0.15) })
	end))
	trackConn(btn.MouseLeave:Connect(function()
		tween(btn, FAST, { BackgroundColor3 = THEME[colorKey] })
	end))
	trackConn(btn.MouseButton1Click:Connect(callback))
end

local function makeStatCard(parent, order, labelText, valueSize, withBar)
	local card = create("Frame", {
		LayoutOrder = order,
		Size = UDim2.new(1 / 3, -6, 1, 0),
		BorderSizePixel = 0,
		Parent = parent,
	}, { corner(4) })
	bind(card, "BackgroundColor3", "Row")
	softStroke(card)

	local lbl = create("TextLabel", {
		Size = UDim2.new(1, -20, 0, 12),
		Position = UDim2.new(0, 10, 0, 8),
		BackgroundTransparency = 1,
		Text = labelText,
		TextSize = 10,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = card,
	})
	bind(lbl, "TextColor3", "SubText")

	local value = create("TextLabel", {
		Size = UDim2.new(1, -20, 0, 24),
		Position = UDim2.new(0, 10, 0, 22),
		BackgroundTransparency = 1,
		Text = "--",
		TextSize = valueSize or 20,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = card,
	})
	bind(value, "TextColor3", "Text")

	local bar = nil
	if withBar then
		local track = create("Frame", {
			Size = UDim2.new(1, -20, 0, 3),
			Position = UDim2.new(0, 10, 1, -8),
			BorderSizePixel = 0,
			Parent = card,
		})
		bind(track, "BackgroundColor3", "Off")
		bar = create("Frame", {
			Size = UDim2.new(0, 0, 1, 0),
			BorderSizePixel = 0,
			Parent = track,
		})
		bind(bar, "BackgroundColor3", "Accent2")
	end

	return value, bar
end

local function makeFeatureCard(parent, order, title, desc, tabKey)
	local card = create("Frame", {
		LayoutOrder = order,
		Size = UDim2.new(1 / 3, -6, 1, 0),
		BorderSizePixel = 0,
		Parent = parent,
	}, { corner(4) })
	bind(card, "BackgroundColor3", "Row")
	softStroke(card)

	local cardIconParts = makeIcon(card, tabKey, {
		size = 24,
		anchor = Vector2.new(0, 0),
		position = UDim2.new(0, 12, 0, 12),
	})
	onTheme(function()
		for _, part in ipairs(cardIconParts) do
			part.inst[part.prop] = THEME.Accent2
		end
	end)

	local titleLabel = create("TextLabel", {
		Size = UDim2.new(1, -24, 0, 18),
		Position = UDim2.new(0, 12, 0, 42),
		BackgroundTransparency = 1,
		Text = title,
		TextSize = 14,
		Font = Enum.Font.GothamBold,
		TextXAlignment = Enum.TextXAlignment.Left,
		Parent = card,
	})
	bind(titleLabel, "TextColor3", "Text")

	local descLabel = create("TextLabel", {
		Size = UDim2.new(1, -24, 0, 26),
		Position = UDim2.new(0, 12, 0, 60),
		BackgroundTransparency = 1,
		Text = desc,
		TextSize = 10,
		Font = Enum.Font.Gotham,
		TextWrapped = true,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Top,
		Parent = card,
	})
	bind(descLabel, "TextColor3", "SubText")

	local openBtn = create("TextButton", {
		Size = UDim2.new(1, -20, 0, 24),
		Position = UDim2.new(0, 10, 1, -34),
		BorderSizePixel = 0,
		Text = "›  OPEN",
		TextSize = 11,
		Font = Enum.Font.GothamBold,
		AutoButtonColor = false,
		Parent = card,
	}, { corner(3) })
	bind(openBtn, "BackgroundColor3", "SubRow")
	bind(openBtn, "TextColor3", "Text")
	softStroke(openBtn)

	trackConn(openBtn.MouseEnter:Connect(function()
		tween(openBtn, FAST, { BackgroundColor3 = THEME.RowHover })
	end))
	trackConn(openBtn.MouseLeave:Connect(function()
		tween(openBtn, FAST, { BackgroundColor3 = THEME.SubRow })
	end))
	trackConn(openBtn.MouseButton1Click:Connect(function()
		selectTab(tabKey)
	end))

	return descLabel
end

local function makeHorizontalRow(parent, order, height)
	return create("Frame", {
		LayoutOrder = order,
		Size = UDim2.new(1, 0, 0, height),
		BackgroundTransparency = 1,
		Parent = parent,
	}, {
		create("UIListLayout", {
			FillDirection = Enum.FillDirection.Horizontal,
			Padding = UDim.new(0, 8),
			SortOrder = Enum.SortOrder.LayoutOrder,
		}),
	})
end

-- ==========================================
-- PÁGINA: HOME
-- ==========================================
local statsRow = makeHorizontalRow(homePage, 1, 58)
local fpsValue = makeStatCard(statsRow, 1, "FPS", 20, false)
local pingValue = makeStatCard(statsRow, 2, "PING", 20, false)
local playersValue, playersBar = makeStatCard(statsRow, 3, "SERVER", 15, true)

local featureRow = makeHorizontalRow(homePage, 2, 118)
local espCardDesc = makeFeatureCard(featureRow, 1, "ESP", "Loot, criaturas e players", "esp")
local autoCardDesc = makeFeatureCard(featureRow, 2, "Automação", "Coleta até 4x e auto-pegar", "automation")
local visualCardDesc = makeFeatureCard(featureRow, 3, "Visual", "Fullbright desligado", "visual")

local featureRow2 = makeHorizontalRow(homePage, 3, 118)
makeFeatureCard(featureRow2, 1, "Config", "Tema, atalhos e diagnóstico", "settings")

-- ==========================================
-- PÁGINA: ESP
-- ==========================================
do
local creaturesRefresh
makeToggleRow(espPage, 1, "Loot", "Itens com valor em $",
	function() return state.espLoot end,
	function(v) setEspCategory("espLoot", v) end)
creaturesRefresh = makeToggleRow(espPage, 2, "Criaturas", "Monstros e entidades",
	function() return state.espCreatures end,
	function(v) setEspCategory("espCreatures", v) end)
makeToggleRow(espPage, 3, "Auto-clique perto de criatura", "Clica na tela quando uma criatura chega perto",
	function() return state.autoClickCreature end,
	function(v)
		AutoClick.set(v)
		if v and not state.espCreatures then
			setEspCategory("espCreatures", true)
			creaturesRefresh(true)
		end
	end)
makeSliderRow(espPage, 4, "Distância do auto-clique", 5, 60,
	function() return CONFIG.AutoClickDistance end,
	function(v) CONFIG.AutoClickDistance = v end)
makeToggleRow(espPage, 5, "Players", "Outros jogadores",
	function() return state.espPlayers end,
	function(v) setEspCategory("espPlayers", v) end)
makeSliderRow(espPage, 6, "Distância do ESP", 50, 1000,
	function() return CONFIG.EspMaxDistance end,
	function(v) CONFIG.EspMaxDistance = v end)
makeStatsRow(espPage, 7)
end

-- ==========================================
-- PÁGINA: AUTOMAÇÃO
-- ==========================================
do
local fastPickupRefresh
fastPickupRefresh = makeToggleRow(automationPage, 1, "Coleta rápida de loot/itens", "Reduz o tempo de segurar os prompts em até 4x",
	function() return state.fastPickupEnabled end,
	function(v) FastPickup.setEnabled(v) end)

makeSegmentedRow(automationPage, 2, "Velocidade de coleta",
	{
		{ key = 1, label = "1x" },
		{ key = 2, label = "2x" },
		{ key = 3, label = "3x" },
		{ key = 4, label = "4x" },
	},
	function() return CONFIG.FastPickupMultiplier end,
	function(mult)
		FastPickup.setMultiplier(mult)
		if not state.fastPickupEnabled then
			FastPickup.setEnabled(true)
			fastPickupRefresh(true)
		end
	end)

makeToggleRow(automationPage, 3, "Auto-pegar perto", "Segura automaticamente itens/loot próximos",
	function() return state.autoPickupNearby end,
	function(v)
		FastPickup.setAutoNearby(v)
		if v then
			fastPickupRefresh(true)
		end
	end)

makeSliderRow(automationPage, 4, "Distância do auto-pegar", 4, 30,
	function() return CONFIG.AutoPickupRange end,
	function(v) CONFIG.AutoPickupRange = v end)
end

-- ==========================================
-- PÁGINA: VISUAL
-- ==========================================
makeToggleRow(visualPage, 1, "Fullbright", "Remove escuridão e neblina",
	function() return state.fullbrightEnabled end, setFullbright)

local diagFrame = nil

-- ==========================================
-- PÁGINA: CONFIG
-- ==========================================
makeThemeGridRow(settingsPage, 1, "Tema", THEME_ORDER,
	function() return currentTheme end,
	function(key) applyTheme(key, true) end)
makeToggleRow(settingsPage, 2, "Atalho de saída", "Shift + Backspace descarrega o script",
	function() return state.exitHotkeyEnabled end,
	function(v) state.exitHotkeyEnabled = v end)
makeButtonRow(settingsPage, 3, "Diagnóstico de jogadores", function()
	diagFrame.Visible = not diagFrame.Visible
end)
makeActionButton(settingsPage, 4, "Descarregar Script", "Danger", unloadScript)

-- ==========================================
-- PAINEL DE DIAGNÓSTICO
-- ==========================================
do
local diagStroke = stroke(THEME.Accent, 1.5, 0.55)
diagFrame = create("Frame", {
	Name = "DiagFrame",
	Size = UDim2.new(0, 480, 0, 340),
	Position = UDim2.new(0.5, -240, 0.5, -170),
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 30,
	Parent = screenGui,
}, { corner(5), diagStroke })
bind(diagFrame, "BackgroundColor3", "Bg")
bind(diagStroke, "Color", "Accent")

local diagTitle = create("TextLabel", {
	Size = UDim2.new(1, -60, 0, 24),
	Position = UDim2.new(0, 12, 0, 6),
	BackgroundTransparency = 1,
	Text = "Diagnóstico de jogadores (tire um print e mande no chat)",
	TextSize = 13,
	Font = Enum.Font.GothamBold,
	TextXAlignment = Enum.TextXAlignment.Left,
	ZIndex = 31,
	Parent = diagFrame,
})
bind(diagTitle, "TextColor3", "Text")

local diagClose = create("TextButton", {
	Size = UDim2.new(0, 24, 0, 24),
	Position = UDim2.new(1, -34, 0, 6),
	BorderSizePixel = 0,
	Text = "×",
	TextSize = 16,
	Font = Enum.Font.GothamBold,
	AutoButtonColor = false,
	ZIndex = 31,
	Parent = diagFrame,
}, { corner(3) })
bind(diagClose, "BackgroundColor3", "Row")
bind(diagClose, "TextColor3", "Text")
trackConn(diagClose.MouseButton1Click:Connect(function()
	diagFrame.Visible = false
end))

local diagScroll = create("ScrollingFrame", {
	Size = UDim2.new(1, -20, 1, -42),
	Position = UDim2.new(0, 10, 0, 34),
	BorderSizePixel = 0,
	ScrollBarThickness = 5,
	CanvasSize = UDim2.new(0, 0, 0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.Y,
	ZIndex = 31,
	Parent = diagFrame,
}, { corner(4) })
bind(diagScroll, "BackgroundColor3", "Row")

local diagLabel = create("TextLabel", {
	Size = UDim2.new(1, -10, 0, 0),
	Position = UDim2.new(0, 6, 0, 4),
	AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1,
	Text = "",
	TextSize = 12,
	Font = Enum.Font.Code,
	TextWrapped = true,
	TextXAlignment = Enum.TextXAlignment.Left,
	TextYAlignment = Enum.TextYAlignment.Top,
	ZIndex = 32,
	Parent = diagScroll,
})
bind(diagLabel, "TextColor3", "Text")

task.spawn(function()
	while not state.unloaded do
		if diagFrame.Parent and diagFrame.Visible then
			local ok, text = pcall(buildDiagnosticText)
			diagLabel.Text = ok and text or ("erro: " .. tostring(text))
		end
		task.wait(1)
	end
end)
end

-- ==========================================
-- BOLINHA
-- ==========================================
local bubbleGradient = create("UIGradient", { Rotation = 45 })
local bubbleRing = stroke(Color3.new(1, 1, 1), 2, 0.6)
local bubble = create("TextButton", {
	Name = "Bubble",
	AnchorPoint = Vector2.new(0.5, 0.5),
	Size = UDim2.new(0, BUBBLE_SIZE, 0, BUBBLE_SIZE),
	Position = UDim2.new(1, -(BUBBLE_SIZE / 2 + 22), 1, -(BUBBLE_SIZE / 2 + 140)),
	BackgroundColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	Text = "",
	AutoButtonColor = false,
	Active = true,
	Visible = false,
	ZIndex = 20,
	Parent = screenGui,
}, { corner(8), bubbleGradient, bubbleRing })
onTheme(function()
	bubbleGradient.Color = ColorSequence.new(THEME.Accent, THEME.Accent2)
end)

local bubbleScale = create("UIScale", { Scale = 1, Parent = bubble })

create("Frame", {
	AnchorPoint = Vector2.new(0.5, 0.5),
	Position = UDim2.new(0.5, 0, 0.5, 0),
	Size = UDim2.new(0, 18, 0, 18),
	Rotation = 45,
	BackgroundColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	ZIndex = 21,
	Parent = bubble,
}, { corner(2) })

local bubbleDotStroke = stroke(THEME.Bg, 2, 0)
local bubbleDot = create("Frame", {
	Size = UDim2.new(0, 14, 0, 14),
	Position = UDim2.new(1, -14, 0, 0),
	BorderSizePixel = 0,
	Visible = false,
	ZIndex = 22,
	Parent = bubble,
}, { corner(3), bubbleDotStroke })
bind(bubbleDot, "BackgroundColor3", "On")
bind(bubbleDotStroke, "Color", "Bg")

-- ==========================================
-- MINIMIZAR / MOSTRAR / ESCONDER
-- ==========================================
local function toPixels(udim2)
	local viewport = screenGui.AbsoluteSize
	return Vector2.new(
		udim2.X.Scale * viewport.X + udim2.X.Offset,
		udim2.Y.Scale * viewport.Y + udim2.Y.Offset
	)
end

local windowAnimating = false
local windowAnimToken = 0
local windowHome = mainFrame.Position

local function refreshVisibility()
	if hiddenByKey or welcomeActive then
		mainFrame.Visible = false
		bubble.Visible = false
		return
	end
	mainFrame.Visible = (not minimized) or windowAnimating
	bubble.Visible = minimized and not windowAnimating
end

local function resetWindowAfterAnimation()
	mainScale.Scale = 1
	mainFrame.Position = windowHome
	panel.GroupTransparency = 0
	shadowImg.ImageTransparency = THEME.Shadow
end

local function playWindowIn()
	panel.GroupTransparency = 1
	shadowImg.ImageTransparency = 1
	tween(panel, SMOOTH, { GroupTransparency = 0 })
	tween(shadowImg, SMOOTH, { ImageTransparency = THEME.Shadow })
end

local function playBubbleIn()
	bubbleScale.Scale = 0.2
	tween(bubbleScale, POP, { Scale = 1 })
end

local function playWindowTransition(minimizing, onDone)
	windowAnimToken += 1
	local token = windowAnimToken

	windowHome = mainFrame.Position
	local sizePx = Vector2.new(mainFrame.Size.X.Offset, mainFrame.Size.Y.Offset)
	local winCenter = toPixels(windowHome) + sizePx / 2
	local bubbleCenter = toPixels(bubble.Position)

	local driver = Instance.new("NumberValue")
	driver.Value = 0

	local conn
	conn = driver.Changed:Connect(function(t)
		if token ~= windowAnimToken then return end
		local k = minimizing and t or (1 - t)
		local scale = 1 - 0.9 * k
		local center = winCenter:Lerp(bubbleCenter, k)
		local topLeft = center - sizePx * scale / 2
		mainScale.Scale = scale
		mainFrame.Position = UDim2.new(0, topLeft.X, 0, topLeft.Y)
		panel.GroupTransparency = k * k
		shadowImg.ImageTransparency = THEME.Shadow + (1 - THEME.Shadow) * k
	end)

	local info = TweenInfo.new(0.34, Enum.EasingStyle.Quint, Enum.EasingDirection.InOut)
	local anim = TweenService:Create(driver, info, { Value = 1 })
	anim.Completed:Connect(function()
		conn:Disconnect()
		driver:Destroy()
		if token == windowAnimToken then
			onDone()
		end
	end)
	anim:Play()
end

local function setMinimized(value)
	if windowAnimating or value == minimized then return end
	minimized = value

	if hiddenByKey then
		refreshVisibility()
		return
	end

	if value then
		windowAnimating = true
		refreshVisibility()
		playWindowTransition(true, function()
			windowAnimating = false
			resetWindowAfterAnimation()
			refreshVisibility()
			playBubbleIn()
		end)
	else
		windowAnimating = true
		refreshVisibility()
		playWindowTransition(false, function()
			windowAnimating = false
			resetWindowAfterAnimation()
			refreshVisibility()
		end)
	end
end

trackConn(minBtn.MouseButton1Click:Connect(function()
	setMinimized(true)
end))

trackConn(closeBtn.MouseButton1Click:Connect(unloadScript))

trackConn(themesBtn.MouseButton1Click:Connect(cycleTheme))

do
local bubbleDragging = false
local bubbleMoved = false
local bubbleDragStart = nil
local bubbleStartPos = nil

trackConn(bubble.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		bubbleDragging = true
		bubbleMoved = false
		bubbleDragStart = input.Position
		bubbleStartPos = toPixels(bubble.Position)
	end
end))

trackConn(UserInputService.InputChanged:Connect(function(input)
	if not bubbleDragging or state.unloaded then return end
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		local delta = input.Position - bubbleDragStart
		if delta.Magnitude > 6 then
			bubbleMoved = true
		end
		if bubbleMoved then
			local viewport = screenGui.AbsoluteSize
			local half = BUBBLE_SIZE / 2
			local x = math.clamp(bubbleStartPos.X + delta.X, half + 4, math.max(viewport.X - half - 4, half + 4))
			local y = math.clamp(bubbleStartPos.Y + delta.Y, half + 4, math.max(viewport.Y - half - 4, half + 4))
			bubble.Position = UDim2.new(0, x, 0, y)
		end
	end
end))

trackConn(UserInputService.InputEnded:Connect(function(input)
	if not bubbleDragging then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		bubbleDragging = false
		if not bubbleMoved and not state.unloaded then
			setMinimized(false)
		end
	end
end))
end

local resizing = false
local dragging = false
local dragStart = nil
local startPos = nil

local function makeDragHandle(handle)
	trackConn(handle.InputBegan:Connect(function(input)
		if windowAnimating or resizing then return end
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = mainFrame.Position
		end
	end))
end
makeDragHandle(topbar)
makeDragHandle(logoArea)

trackConn(UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end))

trackConn(UserInputService.InputChanged:Connect(function(input)
	if not dragging or state.unloaded then return end
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		local delta = input.Position - dragStart
		mainFrame.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end))

do
local MIN_W, MIN_H = 40, 40
local resizeStart = nil
local resizeCorner = nil
local resizeStartSize = nil
local resizeStartPos = nil
local resizeMarks = {}

local function makeResizeHandle(sx, sy)
	local isCorner = sx ~= 0 and sy ~= 0

	local handle = create("TextButton", {
		Name = "ResizeHandle",
		BackgroundTransparency = 1,
		Text = "",
		AutoButtonColor = false,
		ZIndex = 15,
		Parent = mainFrame,
	})

	if isCorner then
		handle.AnchorPoint = Vector2.new(sx < 0 and 0 or 1, sy < 0 and 0 or 1)
		handle.Position = UDim2.new(sx < 0 and 0 or 1, sx < 0 and -4 or 4, sy < 0 and 0 or 1, sy < 0 and -4 or 4)
		handle.Size = UDim2.new(0, 14, 0, 14)
	elseif sy == 0 then
		handle.AnchorPoint = Vector2.new(sx < 0 and 0 or 1, 0.5)
		handle.Position = UDim2.new(sx < 0 and 0 or 1, sx < 0 and -4 or 4, 0.5, 0)
		handle.Size = UDim2.new(0, 8, 1, -28)
	else
		handle.AnchorPoint = Vector2.new(0.5, sy < 0 and 0 or 1)
		handle.Position = UDim2.new(0.5, 0, sy < 0 and 0 or 1, sy < 0 and -4 or 4)
		handle.Size = UDim2.new(1, -28, 0, 8)
	end

	local mark = create("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 0, 0.5, 0),
		Size = isCorner and UDim2.new(0, 6, 0, 6)
			or (sy == 0 and UDim2.new(0, 2, 1, 0) or UDim2.new(1, 0, 0, 2)),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ZIndex = 16,
		Parent = handle,
	}, { corner(100) })
	bind(mark, "BackgroundColor3", "Accent2")
	table.insert(resizeMarks, mark)

	trackConn(handle.MouseEnter:Connect(function()
		tween(mark, FAST, { BackgroundTransparency = 0.25 })
	end))
	trackConn(handle.MouseLeave:Connect(function()
		if not (resizing and resizeCorner and resizeCorner.handle == handle) then
			tween(mark, FAST, { BackgroundTransparency = 1 })
		end
	end))

	trackConn(handle.InputBegan:Connect(function(input)
		if windowAnimating or minimized or hiddenByKey then return end
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			resizing = true
			dragging = false
			resizeStart = input.Position
			resizeCorner = { sx = sx, sy = sy, handle = handle }
			resizeStartSize = Vector2.new(mainFrame.Size.X.Offset, mainFrame.Size.Y.Offset)
			resizeStartPos = mainFrame.Position
			tween(mark, FAST, { BackgroundTransparency = 0.25 })
		end
	end))
end

makeResizeHandle(-1, 0)
makeResizeHandle(1, 0)
makeResizeHandle(0, -1)
makeResizeHandle(0, 1)
makeResizeHandle(-1, -1)
makeResizeHandle(1, -1)
makeResizeHandle(-1, 1)
makeResizeHandle(1, 1)

trackConn(UserInputService.InputChanged:Connect(function(input)
	if not resizing or state.unloaded then return end
	if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
		local delta = input.Position - resizeStart
		local sx, sy = resizeCorner.sx, resizeCorner.sy

		local newW = resizeStartSize.X
		local newH = resizeStartSize.Y
		if sx ~= 0 then newW = math.max(MIN_W, resizeStartSize.X + sx * delta.X) end
		if sy ~= 0 then newH = math.max(MIN_H, resizeStartSize.Y + sy * delta.Y) end

		local shiftX = sx < 0 and (resizeStartSize.X - newW) or 0
		local shiftY = sy < 0 and (resizeStartSize.Y - newH) or 0

		mainFrame.Size = UDim2.new(0, newW, 0, newH)
		mainFrame.Position = UDim2.new(
			resizeStartPos.X.Scale, resizeStartPos.X.Offset + shiftX,
			resizeStartPos.Y.Scale, resizeStartPos.Y.Offset + shiftY
		)
		windowHome = mainFrame.Position
	end
end))

trackConn(UserInputService.InputEnded:Connect(function(input)
	if not resizing then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		resizing = false
		resizeCorner = nil
		for _, mark in ipairs(resizeMarks) do
			tween(mark, FAST, { BackgroundTransparency = 1 })
		end
	end
end))
end

trackConn(UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed or state.unloaded then return end
	if input.KeyCode == CONFIG.ToggleKey then
		hiddenByKey = not hiddenByKey
		refreshVisibility()
		if not hiddenByKey then
			if minimized then
				playBubbleIn()
			else
				playWindowIn()
			end
		end
	end
end))

-- ==========================================
-- ATUALIZAÇÕES AO VIVO (FPS, ping, jogadores, resumos)
-- ==========================================
local frameCount = 0
trackConn(RunService.RenderStepped:Connect(function()
	frameCount += 1
end))

task.spawn(function()
	local last = os.clock()
	while not state.unloaded do
		task.wait(0.5)
		local now = os.clock()
		local fps = frameCount / math.max(now - last, 0.001)
		frameCount = 0
		last = now
		fpsValue.Text = tostring(math.floor(fps + 0.5))

		local ping = 0
		local ok, v = pcall(function()
			return game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
		end)
		if ok and v then
			ping = v
		else
			ping = localPlayer:GetNetworkPing() * 1000
		end
		pingValue.Text = math.floor(ping + 0.5) .. "ms"

		local n = #Players:GetPlayers()
		local maxN = math.max(Players.MaxPlayers, n, 1)
		playersValue.Text = n .. "/" .. maxN .. " players"
		playersBar.Size = UDim2.new(math.clamp(n / maxN, 0, 1), 0, 1, 0)
	end
end)

local lastIconSig = -1
task.spawn(function()
	while not state.unloaded do
		local active = 0
		if state.espLoot then active += 1 end
		if state.espCreatures then active += 1 end
		if state.espPlayers then active += 1 end

		espCardDesc.Text = active > 0
			and (active .. (active == 1 and " categoria ativa" or " categorias ativas"))
			or "Loot, criaturas e players"

		if state.fastPickupEnabled then
			autoCardDesc.Text = "Coleta " .. tostring(CONFIG.FastPickupMultiplier) .. "x"
				.. (state.autoPickupNearby and " + auto-pegar" or "")
		else
			autoCardDesc.Text = "Coleta até 4x e auto-pegar"
		end

		visualCardDesc.Text = state.fullbrightEnabled and "Fullbright ligado" or "Fullbright desligado"

		bubbleDot.Visible = state.espEnabled or state.fullbrightEnabled or state.fastPickupEnabled or state.autoPickupNearby

		local sig = (iconActive("esp") and 1 or 0)
			+ (iconActive("automation") and 2 or 0)
			+ (iconActive("visual") and 4 or 0)
		if sig ~= lastIconSig then
			lastIconSig = sig
			refreshNav(true)
		end
		task.wait(0.4)
	end
end)

task.spawn(function()
	local bright = true
	local pulse = TweenInfo.new(0.9, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut)
	while not state.unloaded do
		for key, nb in pairs(navButtons) do
			if nb.glow and iconActive(key) then
				for _, g in ipairs(nb.glow) do
					tween(g.inst, pulse, { [g.prop] = bright and g.base or (g.base + (1 - g.base) * 0.5) })
				end
			end
		end
		bright = not bright
		task.wait(0.9)
	end
end)

selectTab("home")

-- ==========================================
-- ANIMAÇÃO DE BOAS-VINDAS
-- ==========================================
if CONFIG.WelcomeEnabled then
	welcomeActive = true
	refreshVisibility()

	local splash = create("CanvasGroup", {
		Name = "WelcomeSplash",
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 0, 0.5, 0),
		Size = UDim2.new(0, 300, 0, 124),
		BackgroundColor3 = THEME.Bg,
		BorderSizePixel = 0,
		GroupTransparency = 1,
		ZIndex = 50,
		Parent = screenGui,
	}, { corner(8) })

	local splashScale = create("UIScale", { Scale = 0.85, Parent = splash })

	create("Frame", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		ZIndex = 50,
		Parent = splash,
	}, { create("UIGradient", {
		Rotation = 90,
		Color = ColorSequence.new(THEME.GradTop, THEME.GradBottom),
	}) })

	create("Frame", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		ZIndex = 52,
		Parent = splash,
	}, { corner(8), stroke(THEME.Accent, 1.5, 0.55) })

	local splashBadge = create("Frame", {
		AnchorPoint = Vector2.new(0.5, 0),
		Position = UDim2.new(0.5, 0, 0, 14),
		Size = UDim2.new(0, 34, 0, 34),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		ZIndex = 51,
		Parent = splash,
	}, {
		corner(6),
		create("UIGradient", { Rotation = 45, Color = ColorSequence.new(THEME.Accent, THEME.Accent2) }),
	})
	local splashGem = create("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 0, 0.5, 0),
		Size = UDim2.new(0, 12, 0, 12),
		Rotation = 45,
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		ZIndex = 52,
		Parent = splashBadge,
	}, { corner(1) })

	create("TextLabel", {
		Position = UDim2.new(0, 0, 0, 56),
		Size = UDim2.new(1, 0, 0, 20),
		BackgroundTransparency = 1,
		Text = CONFIG.WelcomeText:upper(),
		TextColor3 = THEME.Text,
		TextSize = 15,
		Font = CONFIG.TitleFont,
		ZIndex = 51,
		Parent = splash,
	})

	create("TextLabel", {
		Position = UDim2.new(0, 0, 0, 80),
		Size = UDim2.new(1, 0, 0, 14),
		BackgroundTransparency = 1,
		Text = localPlayer.DisplayName .. "  •  " .. CONFIG.HubTitle .. " " .. CONFIG.HubVersion,
		TextColor3 = THEME.SubText,
		TextSize = 11,
		Font = Enum.Font.Gotham,
		ZIndex = 51,
		Parent = splash,
	})

	local splashTrack = create("Frame", {
		Position = UDim2.new(0, 22, 1, -16),
		Size = UDim2.new(1, -44, 0, 3),
		BackgroundColor3 = THEME.Off,
		BorderSizePixel = 0,
		ZIndex = 51,
		Parent = splash,
	}, { corner(100) })
	local splashFill = create("Frame", {
		Size = UDim2.new(0, 0, 1, 0),
		BackgroundColor3 = THEME.Accent2,
		BorderSizePixel = 0,
		ZIndex = 52,
		Parent = splashTrack,
	}, { corner(100) })

	task.spawn(function()
		local duration = math.max(CONFIG.WelcomeSeconds, 0.8)

		tween(splash, SMOOTH, { GroupTransparency = 0 })
		tween(splashScale, POP, { Scale = 1 })
		tween(splashGem, TweenInfo.new(0.9, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Rotation = 225 })
		tween(splashFill, TweenInfo.new(duration, Enum.EasingStyle.Quad, Enum.EasingDirection.InOut), {
			Size = UDim2.new(1, 0, 1, 0),
		})

		task.wait(duration)
		if state.unloaded then return end

		tween(splash, SMOOTH, { GroupTransparency = 1 })
		tween(splashScale, SMOOTH, { Scale = 1.08 })
		task.wait(0.32)
		if state.unloaded then return end

		splash:Destroy()
		welcomeActive = false
		refreshVisibility()
		if mainFrame.Visible and not minimized then
			playWindowIn()
		end
	end)
end

-- Atalho de saída: Shift + Backspace descarrega TODO o script
trackConn(UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if state.unloaded or not state.exitHotkeyEnabled then return end
	if UserInputService:GetFocusedTextBox() then return end
	if input.KeyCode == Enum.KeyCode.Backspace
		and (UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) or UserInputService:IsKeyDown(Enum.KeyCode.RightShift)) then
		unloadScript()
	end
end))
