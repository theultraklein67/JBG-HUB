--!nonstrict
local m47 = (function()
local m47 = {}

function m47.IsHitName(k39: string): boolean
	local p36 = k39:lower()
	return p36:match("^hit%d*$") ~= nil or p36:match("^damage%d*$") ~= nil or p36 == "hitframe" or p36 == "hit_frame"
end

function m47.IsHitMarker(k39: string, t68: string): boolean
	return m47.IsHitName(k39) or (k39:lower() == "event" and m47.IsHitName(t68))
end

function m47.RecordHit(k3, k39, t64)
	if t64 < 0 or t64 ~= t64 or t64 == math.huge then
		return
	end
	m47.AddHit(k3.Times, t64)
	local p30 = tonumber(k39:lower():match("^hit(%d+)$") or k39:lower():match("^damage(%d+)$"))
	if p30 and p30 >= 1 then
		k3.IndexedHits = k3.IndexedHits or {}
		k3.IndexedHits[p30] = t64
	end
end

function m47.AddHit(r64: {number}, t64: number)
	if t64 < 0 or t64 ~= t64 or t64 == math.huge then
		return
	end

	for v71, q20 in r64 do
		if math.abs(q20 - t64) < 0.0001 then
			return
		end
	end

	table.insert(r64, t64)
	table.sort(r64)
end

function m47.RecordObserved(k3, k39, t64, m42)
	if t64 < 0 or t64 ~= t64 or t64 == math.huge then
		return
	end
	local p30 = tonumber(k39:lower():match("^hit(%d+)$") or k39:lower():match("^damage(%d+)$")) or m42
	k3.LiveHits = k3.LiveHits or {}
	k3.LiveHits[p30] = t64
end

function m47.ObservedTimes(k3)
	local r64 = {}
	for v71, t64 in k3.LiveHits or {} do
		m47.AddHit(r64, t64)
	end
	return r64
end

function m47.NextHit(r64: {number}, n12: {[number]: boolean}, k47: number, r60: number, p33: number): (number?, number?, {number}?)
	if r60 <= 0 or r60 ~= r60 then
		return nil, nil, nil
	end
	local k59 = nil

	for p30, t64 in r64 do
		if n12[t64] then
			continue
		end

		local v52 = (t64 - k47) / r60
		if v52 < -p33 then
			n12[t64] = true
			k59 = k59 or {}
			table.insert(k59, p30)
			continue
		end

		return p30, v52, k59
	end

	return nil, nil, k59
end

function m47.InRange(t43: CFrame, k47: Vector3, m3: Vector3, v15: Vector3, v52: number, v50: number, k26: number, t12: number): (boolean, string)
	local m41 = k47 + v15 * math.clamp(v52, 0, 0.2) - t43.Position - m3 * math.clamp(v52, 0, 0.2)
	if math.abs(m41.Y) > k26 then
		return false, "Height"
	end

	local p22 = Vector3.new(m41.X, 0, m41.Z)
	if p22.Magnitude > v50 then
		return false, "Range"
	end

	if p22.Magnitude < 0.01 then
		return true, "In range"
	end

	local k22 = Vector3.new(t43.LookVector.X, 0, t43.LookVector.Z)
	if k22.Magnitude < 0.01 then
		return false, "Facing"
	end

	if k22.Unit:Dot(p22.Unit) < math.cos(math.rad(t12 / 2)) then
		return false, "Facing"
	end
	return true, "In range"
end

function m47.SegmentBox(p23: CFrame, k58: Vector3, v23: Vector3, m64: Vector3): number?
	local t43 = p23:PointToObjectSpace(v23)
	local q16 = p23:VectorToObjectSpace(m64 - v23)
	local q19, k33 = 0, 1
	for v71, q4 in {"X", "Y", "Z"} do
		local r43 = if q4 == "X" then t43.X elseif q4 == "Y" then t43.Y else t43.Z
		local n16 = if q4 == "X" then q16.X elseif q4 == "Y" then q16.Y else q16.Z
		local m58 = if q4 == "X" then k58.X elseif q4 == "Y" then k58.Y else k58.Z
		if math.abs(n16) < 0.000001 then
			if math.abs(r43) > m58 / 2 then
				return nil
			end
		else
			local r22 = (-m58 / 2 - r43) / n16
			local r33 = (m58 / 2 - r43) / n16
			q19 = math.max(q19, math.min(r22, r33))
			k33 = math.min(k33, math.max(r22, r33))
			if q19 > k33 then
				return nil
			end
		end
	end
	return q19
end

return m47

end)()

local t23 = (function()
local t23 = {}

-- UNVERIFIED-CANDIDATE: supplied place SHA-256 8d5a4423040135247e9305bcac938949bf3969cdf508f59fe106dd5c54ccc9f7; SixArmPuppetVFX.Timelines visual cues, not measured server contacts.
local r49 = {
	AttackOne = {
		Times = {0.62, 1.33},
		Source = "SixArmPuppetVFX.Timelines.AttackOne: own cues",
	},
	AttackTwo = {
		Times = {0.62, 1.33},
		Source = "SixArmPuppetVFX.Timelines.AttackTwo: own cues",
	},
	Ichimonji = {
		Times = {0.517},
		Source = "IchimonjiVFX.Single.Events: Hit cue",
	},
	DoubleIchimonji = {
		Times = {0.5, 0.933},
		Source = "IchimonjiVFX.Double.Events: Hit1/Hit2 cues",
	},
	Frenzy = {
		Times = {0.28, 0.89, 1.25, 1.76, 1.88, 2.08, 2.52, 3.31},
		OmitVisualIndices = {[5] = true},
		Source = "SixArmPuppetVFX.Timelines.Frenzy: swing cues",
	},
	SpecialFrenzy = {
		Times = {0.26, 0.69, 1.02, 1.17, 1.34, 1.64, 2.01, 2.36, 2.73, 3.15, 3.9},
		OmitVisualIndices = {[4] = true},
		Source = "SixArmPuppetVFX.Timelines.SpecialFrenzy: swing cues",
	},
}

function t23.Build(r38, m49)
	local q53 = {}
	if type(r38) ~= "table" or type(r38.SixArmPuppet) ~= "table" then
		return q53
	end

	for k39, m48 in r49 do
		local r3 = r38.SixArmPuppet[k39]
		local k29 = type(r3) == "string" and r3:match("%d+")
		if k29 then
			q53[k29] = {Name = "Silent Doll/" .. k39, Move = k39, Times = m48.Times, OmitVisualIndices = m48.OmitVisualIndices, Source = m48.Source}
			if m49 and m49[tonumber(k29)] then
				q53[tostring(m49[tonumber(k29)])] = q53[k29]
			end
		end
	end

	return q53
end

function t23.Select(t9, k29, t38, r19, p4, m43, v30)
	if m43 then
		return m43, "Override", nil
	end
	local m48 = r19 and t38 == "SixArmPuppet" and t9[k29]
	if m48 and (m48.Move == "Frenzy" or m48.Move == "SpecialFrenzy") and v30 and next(v30) and #p4 > 0 and #p4 < #m48.Times then
		local r64 = table.clone(m48.Times)
		for p30, t64 in v30 do
			if p30 <= #r64 then
				r64[p30] = t64
			end
		end
		for p30 = 2, #r64 do
			if r64[p30] <= r64[p30 - 1] then
				return p4, "Authored", nil
			end
		end
		for p30 = #r64, 1, -1 do
			if m48.OmitVisualIndices and m48.OmitVisualIndices[p30] and not v30[p30] then
				table.remove(r64, p30)
			end
		end
		return r64, "Foundry indexed candidate", m48.Name
	end
	if #p4 > 0 then
		return p4, "Authored", nil
	end
	if r19 and t38 == "SixArmPuppet" and t9[k29] then
		local r64 = table.clone(m48.Times)
		for p30 = #r64, 1, -1 do
			if m48.OmitVisualIndices and m48.OmitVisualIndices[p30] then
				table.remove(r64, p30)
			end
		end
		return r64, "Foundry visual candidate", m48.Name
	end

	return p4, "Unavailable", nil
end

function t23.Puppet(k39, k7: {[number]: any}, v48, t41, q56)
	local q37 = k7[2]
	if k39 == "PuppetRunnerVFX" and q37 == "Drop" and typeof(k7[4]) == "Instance" then
		if v48 then
			v48.Active = false
		end
		return {Target = k7[3], Dummy = k7[4], Effect = k39, Pending = true, Hits = {}, Expires = math.huge, Active = true, Data = {Name = "Silent Doll/Runner", Kind = "NPC"}}
	end
	if v48 and (q37 == "Fizzle" or q37 == "Stay") then
		v48.Active = false
		return v48
	elseif v48 and q37 == "Aim" and typeof(k7[4]) == "Vector3" then
		v48.Aim = k7[4]
		return v48
	end
	local m54 = k39 == "PuppetRunnerVFX"
	if not ((m54 and q37 == "Lunge") or (not m54 and q37 == "Pounce")) then
		return nil
	end
	local n17 = if m54 then k7[3] else k7[4]
	local q68 = if m54 then k7[4] else k7[5]
	local k47 = if m54 then k7[5] else k7[6]
	local v60 = if m54 then k7[6] else k7[7]
	local k17 = if m54 then k7[7] else (type(k7[8]) == "number" and type(k7[9]) == "number" and k7[8] + k7[9])
	if typeof(n17) ~= "Instance" or typeof(k47) ~= "Vector3" or type(v60) ~= "number" or type(k17) ~= "number" or k17 < 0 or k17 ~= k17 or v60 ~= v60 or k17 == math.huge or math.abs(v60) == math.huge then
		return nil
	end
	local v3 = t41 + v60 + k17 - q56
	if v3 < t41 - 0.025 then
		return nil
	end
	if v48 and v48.Active and v48.Hits[1] and math.abs(v48.Hits[1] - v3) < 0.0001 then
		v48.Victim = q68
		v48.ImpactPosition = k47
		return v48
	end
	if v48 then
		v48.Active = false
	end
	return {Target = if m54 then (v48 and v48.Pending and v48.Target or n17) else k7[3], Dummy = n17, Effect = k39, Victim = q68, ImpactPosition = k47, Aim = v48 and v48.Pending and v48.Effect == k39 and v48.Aim, Move = if m54 then "Runner explosion" else "Doll explosion", Hits = {v3}, Expires = v3 + 0.5, Cue = true, Multi = true, Active = true, Consumed = {}, Data = {Name = if m54 then "Silent Doll/Runner explosion" else "Silent Doll/Doll explosion", Kind = "NPC"}, TimingSource = "Native puppet explosion clock"}
end

function t23.Start(n62, t39, r60, t41, q56, v60)
	local m48 = r49[t39]
	if not m48 or t39 == "Frenzy" or t39 == "SpecialFrenzy" then
		return nil
	end
	local m = if type(v60) == "number" then math.max(q56 - v60, 0) else 0
	if m > 1 or (type(r60) == "number" and (r60 ~= r60 or r60 == math.huge)) then
		return nil
	end
	r60 = if type(r60) == "number" then math.max(r60, 0.1) else 1
	local v28 = {}
	for v71, t64 in m48.Times do
		table.insert(v28, t41 - m + t64 / r60)
	end
	return {Target = n62, Move = t39, Hits = v28, Expires = v28[#v28] + 0.5, Cue = true, Multi = true, Active = true, Consumed = {}, Data = {Name = "Silent Doll/" .. t39, Kind = "NPC"}, TimingSource = "Foundry native-start candidate"}
end

function t23.Landing(n62, k47, q15, t41, q56, v60)
	if typeof(k47) ~= "Vector3" or type(q15) ~= "number" or q15 < 0 or q15 ~= q15 or q15 == math.huge then
		return nil
	end
	local m = if type(v60) == "number" then math.max(q56 - v60, 0) else 0
	if m > 1 then
		return nil
	end
	local v3 = t41 + q15 - m
	return {Target = n62, Move = "Pounce", Hits = {v3}, Expires = v3 + 0.5, ImpactPosition = k47, Cue = true, Multi = true, Active = true, Consumed = {}, Data = {Name = "Silent Doll/Pounce", Kind = "NPC"}, TimingSource = "Foundry landing candidate"}
end

function t23.Contact(n62, t39, t41, q56, v60)
	local m = if type(v60) == "number" then math.max(q56 - v60, 0) else 0
	if m > 0.025 then
		return nil
	end
	return {Target = n62, Move = t39, Hits = {t41 - m}, Expires = t41 + 0.025, Cue = true, Multi = true, Active = true, Consumed = {}, Data = {Name = "Silent Doll/" .. t39, Kind = "NPC"}, TimingSource = "Native slash (reactive)"}
end

return t23

end)()

local n39 = (function()
local n39 = {}

-- Client impact cues; server hit times and parry eligibility are not exported.
n39.Profiles = {
	SwordMonkey = {
		Onigiri = {
			Times = {},
			NativeDash = true,
			Source = "SwordMonkeyVFX.Dash: observed animation-position cue",
		},
		MonkeyOne = {
			Times = {0.817},
			Source = "SwordMonkeyVFX.Timelines.MonkeyOne: swing emission",
		},
		MonkeyTwo = {
			Times = {0.817},
			Source = "SwordMonkeyVFX.Timelines.MonkeyTwo: swing emission",
		},
		DualFrenzy = {
			Times = {1.3, 1.52, 1.74, 1.96, 2.18, 2.4, 2.62, 2.84, 3.617},
			Source = "SwordMonkeyVFX.Timelines.DualFrenzy: stab cues and final emission",
		},
		Cleaver = {
			Times = {1.033},
			Radial = true,
			Source = "SwordMonkeyVFX.Timelines.Cleaver: slam emission",
		},
		Sweep = {
			Times = {1.017},
			Source = "SwordMonkeyVFX.Timelines.Sweep: sweep emission",
		},
		GroundErupt = {
			Times = {0.683},
			Radial = true,
			Source = "SwordMonkeyVFX.Timelines.GroundErupt: plunge cue; later eruptions need native clocks",
		},
	},
	Scorpion = {
		DoublePinch = {
			Times = {0.75, 1.283},
			Source = "ScorpionVFX.Timelines.DoublePinch: First/Second",
		},
		DoubleSting = {
			Times = {0.467, 0.767},
			Source = "ScorpionVFX.Timelines.DoubleSting: First/Second",
		},
		TripleSlam = {
			Times = {0.667, 1.227, 2.225},
			Radial = true,
			Source = "ScorpionVFX.Timelines.TripleSlam: Slam cues",
		},
	},
	Wolf = {
		Bite = {
			Times = {0.5833333333333334},
			Source = "WolfVFX.Timelines.Bite: wolfbite",
		},
		Pounce = {
			Times = {1.4},
			Radial = true,
			Source = "WolfVFX.Timelines.Pounce: impact emission",
		},
	},
	Severed = {
		Slash = {
			Times = {1.2},
			Source = "SeveredVFX.Timelines.Slash",
		},
		DoubleSlash = {
			Times = {1.1333333333333333, 2.816666666666667},
			Source = "SeveredVFX.Timelines.DoubleSlash",
		},
		OverheadSlam = {
			Times = {1.8166666666666667},
			Radial = true,
			Source = "SeveredVFX.Timelines.OverheadSlam: Slam",
		},
		Stomp = {
			Times = {0.6166666666666667},
			Radial = true,
			Source = "SeveredVFX.Timelines.Stomp",
		},
	},
}

function n39.Root(n62)
	return n62:FindFirstChild("HumanoidRootPart") or n62:FindFirstChild("RootPart")
end

function n39.Alive(n62)
	local q29 = n62:FindFirstChildOfClass("Humanoid")
	return if q29 then q29.Health > 0 else n62:FindFirstChildOfClass("AnimationController") ~= nil
end

function n39.Build(r38, m49)
	local t9 = {}
	for v32, r39 in n39.Profiles do
		for t39, m48 in r39 do
			local r3 = r38[v32] and r38[v32][t39]
			local k29 = type(r3) == "string" and r3:match("%d+")
			if k29 then
				local m19 = {Kind = v32, Move = t39, Effect = v32 .. "VFX", Times = m48.Times, NativeDash = m48.NativeDash, Radial = m48.Radial, Source = m48.Source, Name = v32 .. "/" .. t39}
				t9[k29] = m19
				if m49[tonumber(k29)] then
					t9[tostring(m49[tonumber(k29)])] = if m48.NativeDash then table.clone(m19) else m19
				end
			end
		end
	end
	return t9
end

function n39.Dash(k7: {[number]: any}, t41, q56, v60)
	local n62 = k7[3]
	if k7[2] ~= "Dash" or typeof(n62) ~= "Instance" or not n62:IsA("Model") or typeof(k7[4]) ~= "CFrame" or type(k7[5]) ~= "number" or k7[5] ~= k7[5] or k7[5] <= 0 or k7[5] == math.huge then
		return nil
	end
	if v60 ~= nil and (type(v60) ~= "number" or v60 ~= v60 or math.abs(v60) == math.huge) then
		return nil
	end
	local m = if v60 then math.max(q56 - v60, 0) else 0
	local q25 = n39.Root(n62)
	if m > 1 or not q25 or not q25:IsA("BasePart") or not (k7[4].Position.Magnitude < math.huge and k7[4].LookVector.Magnitude < math.huge) then
		return nil
	end
	local v3 = t41 - m
	return {Target = n62, Skill = "Onigiri", Effect = "SwordMonkeyVFX", Frame = k7[4], Distance = math.clamp(k7[5], 0, 80), Hits = {v3}, Expires = v3 + 0.5, Age = m, BeamFrom = k7[4].Position, BeamTo = k7[4].Position + k7[4].LookVector * math.clamp(k7[5], 0, 80), SweepSize = q25.Size, Cue = true, Multi = true, Active = true, Consumed = {}, Data = {Name = "SwordMonkey/Onigiri", Kind = "NPC"}, TimingSource = "Native Onigiri dash cue (reactive)"}
end

function n39.LearnDash(m48, k1, m, m16)
	local t64 = k1.TimePosition - m * math.max(k1.Speed, 0)
	if m48.NativeDash and t64 > 0 and t64 <= k1.Length then
		m48.Times = {t64}
		m48.Distance = m16
		return t64
	end
	return nil
end

return n39

end)()

local t4 = (function()
local t4 = {}

function t4.Id(t68)
	if type(t68) == "number" and t68 > 0 and t68 % 1 == 0 then
		return string.format("%.0f", t68)
	end
	if type(t68) == "string" then
		local k29 = t68:match("[?&]id=(%d+)") or t68:match("(%d+)$")
		if k29 and tonumber(k29) ~= 0 then
			return k29
		end
	end
	return nil
end

function t4.Add(q60, p66, q45)
	for k39, t68 in p66 do
		local q23 = if q45 == "" then tostring(k39) else q45 .. "/" .. tostring(k39)
		if type(t68) == "table" then
			t4.Add(q60, t68, q23)
			continue
		end
		local k29 = t4.Id(t68)
		if not k29 then
			continue
		end
		q60.KnownAnimations[k29] = true
		local m69 = (q23:match("^Weapons/.+/Combat/") or q23:match("^Bases/.+/Combat/")) and (tostring(k39):match("^M1_%d+$") or k39 == "RunningAttack" or k39 == "Critical" or k39 == "Lunge")
		local r59 = (q23:match("^Skills/") or q23:match("^General/Spellcasting/")) and not q23:lower():find("victim", 1, true)
		local m37 = q23:match("^Mobs/") and not ({Idle = true, Walk = true, Run = true, Dormant = true, Wake = true, Stagger = true, Hit1 = true, Hit2 = true, Hit3 = true, HeavyVictim = true, WallIdle = true, WallJump = true, WallLand = true, Enchant = true, RockPickup = true, SpitCharge = true, Spawn = true, Awakening = true})[k39]
		if not (m69 or r59 or m37) then
			continue
		end
		local v32 = if r59 then "Skill" elseif m37 then "NPC" else "Weapon"
		if not q60.Catalog[k29] then
			q60.Catalog[k29] = {Name = q23, Paths = {}, Skills = {}, Kind = v32, Times = {}}
		elseif r59 then
			q60.Catalog[k29].Kind = "Skill"
		end
		q60.Catalog[k29].Paths[q23] = true
		if r59 then
			q60.SkillNames[tostring(k39)] = q23
		end
	end
end

function t4.AddR15(q60, v36)
	for p43, k49 in v36 do
		local k29 = t4.Id(k49)
		local k3 = q60.Catalog[t4.Id(p43)]
		if k29 then
			q60.KnownAnimations[k29] = true
			if k3 then
				if not q60.Catalog[k29] then
					q60.Catalog[k29] = {Name = k3.Name .. " [R15]", Paths = {}, Skills = {}, Kind = k3.Kind, Times = {}}
				end
				for q45 in k3.Paths do
					q60.Catalog[k29].Paths[q45] = true
				end
				for t59 in k3.Skills do
					q60.Catalog[k29].Skills[t59] = true
				end
				if k3.Kind == "Skill" then
					q60.Catalog[k29].Kind = "Skill"
				end
			end
		end
	end
end

function t4.Resolve(q60, k29, t2, r20)
	if q60.Catalog[k29] then
		return q60.Catalog[k29]
	end
	if q60.KnownAnimations[k29] then
		return nil
	end
	local q45 = q60.SkillNames[t2]
	if not q45 and type(r20) == "string" and r20 ~= "" then
		q45 = "Skills/Observed/" .. r20
	end
	if not q45 then
		return nil
	end

	local k3 = {Name = q45, Paths = {[q45] = true}, Skills = {}, Kind = "Skill", Times = {}}
	q60.Catalog[k29] = k3
	return k3
end

function t4.Matches(k3, t59)
	if k3.Kind ~= "Skill" then
		return false
	end
	if k3.Skills[t59] then
		return true
	end
	for q45 in k3.Paths do
		if ("/" .. q45 .. "/"):find("/" .. t59 .. "/", 1, true) then
			return true
		end
	end
	return false
end

function t4.TagSkills(q60, m39, t1)
	for k39 in m39 do
		for v71, k3 in q60.Catalog do
			if k3.Kind ~= "Skill" then
				continue
			end
			for q45 in k3.Paths do
				local n33 = q45:match("([^/]+)$")
				if n33 == k39 or (t1[k39] and table.find(t1[k39], n33)) then
					k3.Skills[k39] = true
					break
				end
			end
		end
	end
end

return t4

end)()

local m18 = (function()
local m18 = {}

function m18.Read(m29: any, k51: ({[number]: any}, number?) -> (), n45: any, ...: any)
	if typeof(n45) == "buffer" then
		local t8, v60 = m29.DecodeBatch(n45, ...)
		if t8 then
			for v71, k7 in t8 do
				k51(k7, v60)
			end
		end
	elseif n45 == "__batch" then
		local t8, v60 = ...
		if type(t8) ~= "table" then
			return
		end
		for v71, m19 in t8 do
			if type(m19) ~= "table" or type(m19[1]) ~= "number" then
				continue
			end
			local k7 = {n = m19[1]}
			for p30 = 1, m19[1] do
				if m19[p30 + 1] ~= "\0" then
					k7[p30] = m19[p30 + 1]
				end
			end
			k51(k7, v60)
		end
	else
		k51(table.pack(n45, ...), nil)
	end
end

return m18

end)()

local r52 = (function()
local r52 = {}

function r52.AnimationIds(q59, m49)
	local q53 = {}
	if type(q59) ~= "table" or type(q59.Shura) ~= "table" or type(q59.Shura.RedLine) ~= "string" then
		return q53
	end
	local k29 = q59.Shura.RedLine:match("(%d+)$")
	if k29 then
		q53[k29] = true
		if m49[tonumber(k29)] then
			q53[tostring(m49[tonumber(k29)])] = true
		end
	end
	return q53
end

function r52.Start(n62, q15, m51, q56, v60)
	if type(q15) ~= "number" then
		q15 = 0.467 -- Native RedLineVFX.Play default, used only when its delay argument is absent.
	end
	if q15 < 0 or q15 ~= q15 or q15 == math.huge then
		return nil, "Invalid native delay"
	end
	local m = 0
	if type(v60) == "number" then
		m = math.max(q56 - v60, 0)
		if m > 1 then
			return nil, "Stale native cue"
		end
	end
	return {
		Target = n62,
		Cue = true,
		Active = true,
		At = m51 + q15 - m,
		Delay = q15,
		Age = m,
		Expires = m51 + q15 + 0.5,
		TimingName = "RedLine",
		TimingSource = if type(v60) == "number" then "Native RedLine batch" else "Native RedLine receipt",
		Data = {
			Name = "Skills/Shura/RedLine",
			Kind = "Skill",
		},
		Consumed = {},
		Sent = false,
	}, nil
end

return r52

end)()

local v49 = (function()
local v49 = {}

local function t22(t68)
	return type(t68) == "number" and t68 == t68 and math.abs(t68) < math.huge
end

local function r68(t68)
	return typeof(t68) == "Vector3" and t22(t68.X) and t22(t68.Y) and t22(t68.Z)
end

function v49.Linear(n62, k29, t59, t43, q16, r60, p34, t41, q56, v60)
	if (type(k29) ~= "string" and not t22(k29)) or not r68(t43) or not r68(q16) or q16.Magnitude < 0.01 or not t22(r60) or r60 <= 0 or not t22(p34) or p34 <= 0 then
		return nil
	end
	local m = if t22(v60) then math.max(q56 - v60, 0) else 0
	if m >= p34 then
		return nil
	end
	return {Target = n62, ProjectileId = k29, Transport = t59, Mode = "Linear", Origin = t43, Velocity = q16 * r60, Started = t41 - m, Life = p34, Expires = t41 - m + p34, Projectile = true, Cue = true, Active = true, Sent = false, Consumed = {}, Data = {Name = t59, Kind = "Skill"}, TimingSource = "Native skill projectile"}
end

function v49.Targeted(n62, k29, t59, t43, q24, k17, r5, t41, q56, v60)
	local k47 = if typeof(q24) == "Instance" and q24:IsA("BasePart") then q24.Position else q24
	if not r68(k47) or not t22(k17) or k17 <= 0 then
		return nil
	end
	local p = v49.Linear(n62, k29, t59, t43, (k47 - t43) / k17, 1, k17, t41, q56, v60)
	if p then
		p.Mode = "Targeted"
		p.Goal = q24
		p.EndPosition = k47
		p.Bend = r5
	end
	return p
end

function v49.Physical(n62, r45, t41)
	if typeof(r45) ~= "Instance" or not r45:IsA("BasePart") or not r45.Parent or r45:GetAttribute("Ended") then
		return nil
	end
	return {Target = n62, Part = r45, ProjectileId = r45, Skill = "SpiritFire", Transport = "SpiritFirePhysical", Mode = "Physical", Origin = r45.Position, Velocity = r45.AssemblyLinearVelocity, ObservedPosition = r45.Position, ObservedAt = t41, Started = t41, Life = math.huge, Expires = math.huge, Projectile = true, Cue = true, Active = true, Sent = false, Consumed = {}, Data = {Name = "SpiritFire flight", Kind = "Skill"}, TimingSource = "Native physical fireball"}
end

function v49.Advance(p, m, t41)
	if p.Part then
		if not p.Part.Parent or p.Part:GetAttribute("Ended") then
			p.Active = false
			return
		end
		t41 = t41 or (p.Started + m)
		local k47 = p.Part.Position
		local v68 = p.Part.AssemblyLinearVelocity
		if r68(v68) and v68.Magnitude > 0.01 then
			p.Velocity = v68
		elseif k47 ~= p.ObservedPosition and t41 > p.ObservedAt then
			p.Velocity = (k47 - p.ObservedPosition) / (t41 - p.ObservedAt)
		end
		if k47 ~= p.ObservedPosition then
			p.ObservedPosition = k47
			p.ObservedAt = t41
		end
		p.Origin = k47
		p.Started = t41
		return
	end
	if not p.Step then
		return
	end
	local t46 = p.State.phase
	while p.State.clock < m do
		local n15 = math.min(m - p.State.clock, 1 / 120)
		p.Step(p.State, n15)
		p.State.clock += n15
	end
	if p.ResetOnPhase and p.State.phase ~= t46 then
		p.Sent = false
		table.clear(p.Consumed)
		if p.State.phase == "held" then
			p.Active = false
		end
	end
end

function v49.Arrow(k7: {[number]: any}, t41, q56, v60, n28)
	local m = if t22(v60) then math.max(q56 - v60, 0) else 0
	if not t22(k7[4]) or not r68(k7[5]) or not r68(k7[6]) then
		return nil, "Invalid arrow packet"
	end
	local p = {
		Target = k7[3],
		ProjectileId = k7[4],
		Transport = "Arrow",
		Mode = k7[2],
		Origin = k7[5],
		Started = t41 - m,
		Projectile = true,
		Cue = true,
		Active = true,
		Sent = false,
		Consumed = {},
		Data = {Name = "Arrow", Kind = "Skill"},
		TimingSource = "Projectile trajectory",
	}
	if k7[2] == "Spawn" then
		if k7[6].Magnitude < 0.01 then
			return nil, "Invalid arrow direction"
		end
		p.Direction = k7[6].Unit
		p.Speed = if type(k7[7]) == "number" then k7[7] else 140
		p.Life = if type(k7[8]) == "number" then k7[8] else 1.2
		p.Gravity = if type(k7[10]) == "number" then math.max(k7[10], 0) else 0
		if not t22(p.Speed) or p.Speed <= 0 or not t22(p.Life) or p.Life <= m or not t22(p.Gravity) then
			return nil, "Invalid arrow trajectory"
		end
		if type(k7[12]) == "table" and typeof(k7[12].Target) == "Instance" then
			if not n28 then
				return nil, "Native homing decoder unavailable"
			end
			p.Homing = n28
			p.HomingState = n28.new(p.Origin, p.Direction, p.Speed, table.clone(k7[12]))
		end
	elseif k7[2] == "Seek" then
		if typeof(k7[7]) ~= "Instance" or not k7[7]:IsA("BasePart") or not t22(k7[8]) or k7[8] <= 0 or not t22(k7[9]) or k7[9] < 0 then
			return nil, "Invalid seeking arrow"
		end
		for v71, v41 in p.Target:GetDescendants() do
			if v41:IsA("Motor6D") and v41:GetAttribute("WeaponMotor") and not v41:GetAttribute("SidearmMotor") and v41.Part1 then
				if (v41.Part1.Position - p.Origin).Magnitude <= 14 then
					p.Origin = v41.Part1.Position
				end
				break
			end
		end
		p.Control = k7[6]
		p.Aim = k7[7]
		p.EndPosition = k7[7].Position
		p.Duration = k7[8]
		p.Lock = k7[9]
		p.Life = k7[8] + 1.5
	else
		return nil, "Unsupported arrow method"
	end
	if m >= p.Life then
		return nil, "Expired arrow packet"
	end
	p.Expires = p.Started + p.Life
	return p, nil
end

function v49.Carrier(k29, v32, n62, p23, r60, k20, v60, t41, q56)
	if type(k29) ~= "string" or type(v32) ~= "string" or typeof(p23) ~= "CFrame" or not t22(r60) or r60 <= 0 or not t22(k20) or not t22(v60) or k20 <= q56 then
		return nil
	end
	return {
		Target = n62,
		ProjectileId = k29,
		Transport = "Carrier",
		Mode = "Carrier",
		Frame = p23,
		Speed = r60,
		Stamp = v60,
		Started = t41 - math.max(q56 - v60, 0),
		Expires = t41 + k20 - q56,
		Life = k20 - v60,
		Projectile = true,
		Cue = true,
		Active = true,
		Sent = false,
		Consumed = {},
		Data = {Name = v32, Kind = "Skill"},
		TimingSource = "Corrected skill projectile",
	}
end

function v49.Correct(p, p23, v60, t41, q56)
	if p.Active and typeof(p23) == "CFrame" and t22(v60) and v60 > p.Stamp then
		p.Frame = p23
		p.Stamp = v60
		p.Started = t41 - math.max(q56 - v60, 0)
		p.Life = p.Expires - p.Started
	end
end

function v49.Position(p, m)
	if p.Step then
		local q60 = table.clone(p.State)
		if q60.out then
			q60.out = table.clone(q60.out)
		end
		if q60.back then
			q60.back = table.clone(q60.back)
		end
		while q60.clock < m do
			local n15 = math.min(m - q60.clock, 1 / 120)
			p.Step(q60, n15)
			q60.clock += n15
		end
		return q60.position
	elseif p.Sample then
		return p.Sample(m)
	elseif p.Mode == "Linear" or p.Mode == "Physical" then
		return p.Origin + p.Velocity * m
	elseif p.Mode == "Targeted" then
		local q24 = if typeof(p.Goal) == "Instance" and p.Goal.Parent then p.Goal.Position else p.EndPosition
		local v1 = math.clamp(m / p.Life, 0, 1)
		return p.Origin:Lerp(q24, v1) + p.Bend * math.sin(v1 * math.pi)
	elseif p.Mode == "Carrier" then
		return p.Frame.Position + p.Frame.LookVector * p.Speed * m
	elseif p.HomingState then
		return p.Homing.at(table.clone(p.HomingState), m)
	elseif p.Mode == "Spawn" then
		return p.Origin + p.Direction * p.Speed * m - Vector3.new(0, p.Gravity * m * m / 2, 0)
	end
	local v1 = math.clamp(m / p.Duration, 0, 1)
	local k47 = p.EndPosition
	if not p.Locked and p.Aim.Parent then
		k47 = p.Aim.Position
	end
	local p47 = p.Origin:Lerp(p.Control, v1):Lerp(p.Control:Lerp(k47, v1), v1)
	if m >= p.Duration then
		local p69 = p.Aim.Parent and (p.Aim.Position - k47).Magnitude <= 4.5
		local q43 = p.OvershootAt or math.max(p.CurrentAge or 0, p.Duration + (if p69 then 0.25 else 0))
		p47 += (k47 - p.Control) * (2 / p.Duration) * math.max(m - q43, 0)
	end
	return p47
end

function v49.Predict(p, t41, p45, v68, t29, t6)
	local m = math.max(t41 - p.Started, 0)
	t29 = math.min(t29, p.Life - m)
	if t29 <= 0 then
		return nil, "Projectile expired"
	end
	v49.Advance(p, m, t41)
	if not p.Active then
		return nil, "Projectile ended"
	end
	m = math.max(t41 - p.Started, 0)
	if p.HomingState then
		p.Homing.at(p.HomingState, m)
	elseif p.Mode == "Seek" then
		p.CurrentAge = m
		if not p.Locked and p.Aim.Parent then
			p.EndPosition = p.Aim.Position
		end
		if m >= p.Duration - p.Lock then
			p.Locked = true
		end
		if not p.OvershootAt and m >= p.Duration and (not p.Aim.Parent or (p.Aim.Position - p.EndPosition).Magnitude > 4.5 or m - p.Duration >= 0.25) then
			p.OvershootAt = m
		end
	end
	local t64 = 0
	local v23 = v49.Position(p, m)
	local k60 = if p.Mode == "Linear" or p.Mode == "Physical" or p.Mode == "Carrier" or (p.Mode == "Spawn" and not p.HomingState and p.Gravity == 0) then t29 else 1 / 60
	while t64 < t29 do
		local q40 = math.min(t64 + k60, t29)
		local m64 = v49.Position(p, m + q40)
		local k12 = nil
		for v71, r45 in p45 do
			local r23 = m47.SegmentBox(r45.CFrame, r45.Size + (p.HitSize or Vector3.zero), v23 - v68 * t64, m64 - v68 * q40)
			if r23 and (not k12 or r23 < k12) then
				k12 = r23
			end
		end
		local v19 = if k12 then v23:Lerp(m64, k12) else m64
		if t6 and t6(v23, v19) then
			return nil, "Projectile occluded"
		end
		if k12 then
			return t64 + (q40 - t64) * k12, "Projectile approaching"
		end
		t64 = q40
		v23 = m64
	end
	return nil, "Projectile misses predicted body path"
end

return v49

end)()

local p59 = (function()
local p59 = {}

p59.Aliases = {
	Reflect = {"ReflectBeam", "ReflectImpale"},
	Crosswind = {"Crosswind", "RefinedCrosswind", "CrosswindRework"},
	Heartpiercer = {"Heartpiercer", "HeartpiercerFullCharge"},
	Hold = {"GashadokuGrab"},
	XSlash = {"GashadokuXSlash", "GashadokuSlash"},
	DoubleSpell = {"GashadokuDoubleSpell"},
	MikiriCounter = {"MikiriStartup", "MikiriUser"},
	Sanctuary = {"SanctuaryStartup", "SanctuaryHit", "SanctuaryAoE"},
	SecondSpring = {"SecondSpringMiss", "SecondSpringHit"},
	Cleanse = {"Cleanse", "CleanseDetonate", "CleanseChained"},
	Ascension = {"Ascension", "AscensionAim", "AscensionShot"},
	SteelThrust = {"Thrust"},
	SteelKazehana = {"Kazehana"},
	SteelCyclone = {"Cyclone"},
	SteelDivineWind = {"DivineWind"},
	SteelHisagi = {"Hisagi", "HisagiRecast"},
	Hisagi = {"Hisagi", "HisagiRecast"},
	SteelWindDance = {"WindDance", "WindDanceV2"},
	WindDance = {"WindDance", "WindDanceV2"},
	Samsara = {"Samsara", "SamsaraM2", "SamsaraCatch", "SamsaraClone"},
	SealOfOpposites = {"SealOfOpposites", "SealOfOppositesRecast"},
	BoulderRoll = {"BoulderRoll", "BoulderRollHit"},
	FangLock = {"FangLock", "FangLockHit"},
	AncestorMask = {"AncestorMask", "AncestorMaskPounce"},
	FeatherVolley = {"FeatherVolley", "FeatherVolleyAerial"},
	SilentCleave = {"SilentCleave", "SilentCleaveAerial"},
	BreathlessImpact = {"BreathlessImpact", "BreathlessImpact2"},
	Rupture = {"Rupture", "Rupture2"},
	EchoingFist = {"EchoingFist", "EchoingFistLeft", "EchoingFistRight", "EchoingFistKickup"},
	AllHeavens = {"AllHeavensGround", "AllHeavensAir"},
	HeavensMandate = {"HeavensMandateFly", "HeavensMandateHit"},
	Torrent = {"TorrentStartup", "TorrentHit"},
	Incarnation = {"Incarnation1", "Incarnation2"},
	DragonSlam = {"DragonSlamInitial", "DragonSlam"},
	DragonFist = {"DragonFist", "DragonFistWindup", "DragonUppercut"},
	Reversal = {"ReversalUser1", "ReversalUser2"},
}

p59.Carriers = {
	ArcSpear = "ArcSpear",
	DrownedMoon = "DrownedMoon",
	TomoesOrb = "TomoesOrbs",
	EpitaphFeather = "Epitaph",
	SpiritKunai = "SpiritKunai",
	SpiritFire = "SpiritFire",
	DragonFang = "DragonFang",
	CallForth = "CallForth",
	XSlash = "XSlash",
}

p59.Launchers = {Marksmen = true, ThirdBlossom = true, DartToss = true, FeatherVolley = true, AllHeavens = true, ReturningLight = true, SamsaraWheel = true, SpiritKunai = true, CallForth = true, DrownedMoon = true, ArcSpear = true, TomoesOrbs = true, Epitaph = true, SpiritFire = true}

p59.AnimationProfiles = {
	Heartpiercer = {
		Effect = "HeartpiercerVFX",
		Times = {
			0.55,
		},
		Source = "HeartpiercerVFX.Config.HIT_AT: follows the real held/released track position",
	},
	Ichimonji = {
		Effect = "IchimonjiVFX",
		Times = {
			0.517,
		},
		Source = "IchimonjiVFX.Single.Events.Hit",
	},
	RainOfFate = {
		Effect = "RainOfFateVFX",
		Times = {
			0.6666666666666666,
		},
		Source = "RainOfFateVFX.Cast: Inkslash cue; falling rain needs separate contacts",
	},
	Condemn = {
		Effect = "BlackHuntsmanCondemnVFX",
		Times = {
			0.95,
		},
		Source = "BlackHuntsmanCondemnVFX.Cast: hitAt charge cue; later shots are separate",
	},
	Writhe = {
		Effect = "WritheVFX",
		Times = {
			0.583,
		},
		Radial = true,
		Source = "WritheVFX.Cast: animation-position slam cue",
	},
	Shred = {
		Effect = "ShredVFX",
		Times = {
			0.567,
			1.2,
		},
		Source = "ShredVFX.Cast: rend and slam animation cues",
	},
	DoomSpiral = {
		Effect = "DoomSpiralVFX",
		Times = {
			0.2,
			0.38,
			0.56,
			0.74,
			0.983,
		},
		Radial = true,
		Source = "DoomSpiralVFX.Cast: spin and slam animation cues",
	},
}

function p59.AnimationProfile(k3, m8)
	if k3.Kind ~= "Skill" then
		return nil
	end
	if m8 and p59.AnimationProfiles[m8] and t4.Matches(k3, m8) then
		return p59.AnimationProfiles[m8], m8
	end
	local m48 = nil
	local t59 = nil
	for k39, m19 in p59.AnimationProfiles do
		if t4.Matches(k3, k39) then
			if m48 then
				return nil
			end
			m48 = m19
			t59 = k39
		end
	end
	return m48, t59
end

function p59.CancelledSkill(k18, q37)
	if q37 ~= "Cancel" and q37 ~= "Stop" and q37 ~= "Whiff" and q37 ~= "Halt" then
		return nil
	end
	for k39, m48 in p59.AnimationProfiles do
		if m48.Effect == k18 then
			return k39
		end
	end
	return nil
end

p59.Reactive = {
	TwinPalmsVFX = {Hit = "TwinPalms"},
	BreathlessImpactVFX = {Hit = "BreathlessImpact"},
	RuptureVFX = {Palm = "Rupture"},
	TenThousandCorrectionsVFX = {Strike = "TenThousandCorrections"},
	EchoingFistVFX = {Kickdown = "EchoingFist"},
	CamelliaCrosswindVFX = {Jab = "Crosswind"},
	CrosswindVFX = {Jab = "Crosswind"},
	SakuraDanceVFX = {Slash = "SakuraDance"},
	DoubleCrossVFX = {Slash = "DoubleCross"},
	KazehanaVFX = {Slash = "Kazehana"},
	SteelKazehanaVFX = {Slash = "SteelKazehana"},
	ThrustVFX = {WindThrust = "Thrust"},
	SteelThrustVFX = {WindThrust = "SteelThrust"},
	CycloneVFX = {Sweep = "Cyclone"},
	SteelCycloneVFX = {Sweep = "SteelCyclone"},
	WindDanceVFX = {Slash = "WindDance"},
	SteelWindDanceVFX = {Slash = "SteelWindDance"},
	CoatedSlashVFX = {Slash = "CoatedSlash"},
	OdeToBalanceVFX = {Pierce = "OdeToBalance"},
	SereneDanceVFX = {Slash = "SereneDance"},
	HeavensMandateVFX = {Cleave = "HeavensMandate"},
	TorrentVFX = {Strike = "Torrent"},
	GrandReverieVFX = {Sweep = "GrandReverie", Cut = "GrandReverie"},
	DragonRushVFX = {Punch = "DragonRush"},
	SecondSpringVFX = {Sweep = "SecondSpring"},
	SealOfOppositesVFX = {Slash = "SealOfOpposites", Swing = "SealOfOpposites"},
	SteelSeveranceVFX = {Cut = "SteelSeverance"},
	HeartPathVFX = {VerticalSlash = "VerticalSlash", PaintingCut = "LandscapePainting"},
}

p59.ProjectileEffects = {
	ThirdBlossomVFX = "ThirdBlossom",
	CelestialDartVFX = "CelestialDarts",
	FeatherVolleyVFX = "FeatherVolley",
	ReflectVFX = "Reflect",
	NoteVFX = "MusicalNote",
	EchoVFX = "EchoChamber",
	HeartPathVFX = "AllHeavens",
	SamsaraWheelVFX = "ReturningLight",
	ShurikenReelVFX = "ShurikenReel",
	BlackHuntsmanAbsolutionVFX = "Absolution",
	ScorpionVFX = "Scorpion poison",
}

p59.Timed = {
	PassingBellVFX = {Method = "Play", Skill = "PassingBell", Delay = 0.483},
	IronLotusVFX = {Method = "Play", Skill = "IronLotus", Delay = 0.7},
	CamelliaCrosswindVFX = {Method = "Start", Skill = "Crosswind", Field = "hitAt"},
	ExileVFX = {Method = "Start", Skill = "Exile", Field = "sweepAt"},
}

p59.Stop = {
	ThirdBlossomVFX = {Fade = true},
	CelestialDartVFX = {Fade = true},
	NoteVFX = {Fade = true},
	EchoVFX = {Fade = true},
	HeartPathVFX = {GlassEnd = true, GlassImpact = true},
	SamsaraWheelVFX = {Fade = true, Dissolve = true, Catch = true, Deflect = true},
	ShurikenReelVFX = {Stick = true, Miss = true, Clear = true, Deflect = true},
	ScorpionVFX = {Fade = true},
}

local function r41(t68)
	return type(t68) == "number" and t68 == t68 and math.abs(t68) < math.huge
end

local function k53(n62)
	return n62 and n62:FindFirstChild("HumanoidRootPart")
end

local function n34(k7: {[number]: any}, t59, k29, t43, q16, r60, p34, t41, q56, v60)
	return v49.Linear(k7[3], k29, t59, t43, q16, r60, p34, t41, q56, v60)
end

function p59.Projectile(k39, k7: {[number]: any}, t41, q56, v60, t40)
	local q37 = k7[2]
	local t59 = p59.ProjectileEffects[k39]
	if not t59 then
		return nil
	end
	local p = nil
	if k39 == "ScorpionVFX" and q37 == "Shot" and typeof(k7[6]) == "Vector3" and k7[6].Magnitude > 0.01 and r41(k7[7]) and k7[7] > 0 and r41(k7[8]) and k7[8] > 0 then
		p = n34(k7, t59, k7[4], k7[5], k7[6].Unit, k7[7], k7[8] / k7[7], t41, q56, v60)
		if p then
			p.Data.Kind = "NPC"
			p.HitSize = Vector3.new(0.7, 0.7, 0.7)
			p.TimingSource = "ScorpionVFX.Shot: native poison trajectory"
		end
	elseif k39 == "ThirdBlossomVFX" and q37 == "Spawn" and typeof(k7[6]) == "Vector3" and k7[6].Magnitude > 0.01 then
		p = n34(k7, t59, k7[4], k7[5], k7[6].Unit, k7[7], k7[8], t41, q56, v60)
	elseif k39 == "CelestialDartVFX" and q37 == "Spawn" and typeof(k7[6]) == "Vector3" and k7[6].Magnitude > 0.01 then
		p = n34(k7, t59, k7[4], k7[5], k7[6].Unit, if type(k7[7]) == "number" then k7[7] else 150, if type(k7[8]) == "number" then math.clamp(k7[8], 0, 3) else 0.6, t41, q56, v60)
	elseif k39 == "FeatherVolleyVFX" and q37 == "Throw" and r41(k7[6]) and k7[6] > 0 and r41(k7[7]) then
		p = n34(k7, t59, t41, k7[4], k7[5], k7[6], k7[7] / k7[6], t41, q56, v60)
	elseif k39 == "ReflectVFX" and q37 == "Beam" and r41(k7[6]) and r41(k7[7]) then
		local q16 = k7[5]
		if typeof(q16) == "Vector3" then
			q16 = Vector3.new(q16.X, 0, q16.Z)
			if q16.Magnitude > 0.01 then
				p = n34(k7, t59, t41, k7[4], q16.Unit, math.clamp(k7[6], 1, 600), math.clamp(k7[7], 1, 80) / math.clamp(k7[6], 1, 600), t41, q56, v60)
			end
		end
	elseif k39 == "NoteVFX" and q37 == "Spawn" then
		p = n34(k7, t59, k7[4], k7[5], k7[6], if type(k7[7]) == "number" then k7[7] else 90, if type(k7[8]) == "number" then k7[8] else 1.6, t41, q56, v60)
		if p and t40.Instruments then
			p.HitSize = t40.Instruments.Projectile.SIZE
		end
	elseif k39 == "EchoVFX" and q37 == "Launch" and r41(k7[8]) then
		p = n34(k7, t59, "ring", k7[4], k7[5], k7[6], k7[9], t41, q56, k7[8])
		if p and r41(k7[7]) and k7[7] >= 0 then
			p.HitSize = Vector3.new(k7[7] * 2, 0.6, k7[7] * 2)
		end
	elseif k39 == "HeartPathVFX" and q37 == "GlassLaunch" and t40.HeartPathFlow and typeof(k7[5]) == "Vector3" and typeof(k7[6]) == "Vector3" then
		local v22 = t40.HeartPathFlow
		local p34 = if k7[10] then v22.GuidedLifetime else v22.ShotLifetime
		p = n34(k7, t59, k7[4], k7[5], k7[6], v22.ShotSpeed, p34, t41, q56, k7[9])
		if p then
			p.Mode = "Stepped"
			p.State = {clock = 0, position = k7[5], direction = k7[6]}
			p.HitSize = Vector3.new(2, 2, 2) * v22.ShotRadius
			p.Step = function(q60, n15)
				local q25 = typeof(k7[7]) == "Instance" and k53(k7[7])
				local q24 = if q25 then q25.Position + q25.AssemblyLinearVelocity * 0.035 else q60.position + q60.direction * 30
				q60.position, q60.direction = v22.step(q60.position, q60.direction, q24, n15, if k7[10] then v22.GuidedTurn else nil)
			end
		end
	elseif k39 == "SamsaraWheelVFX" and q37 == "Launch" and t40.SamsaraWheelPath and typeof(k7[4]) == "Vector3" and typeof(k7[5]) == "Vector3" then
		local q45 = t40.SamsaraWheelPath
		local q16 = q45.flat(k7[5])
		if q16 then
			p = n34(k7, t59, "wheel", k7[4], q16, 1, q45.OUT_TIME + q45.BACK_LIMIT + 1.5, t41, q56, v60)
			if p then
				p.Mode = "Stepped"
				p.Path = q45
				p.Rate = k7[6]
				p.ResetOnPhase = true
				p.State = {clock = 0, position = k7[4], phase = "out", out = q45.newOut(k7[4], q16)}
				p.Step = function(q60, n15)
					if q60.phase == "out" then
						local r17
						q60.position, r17 = q45.out(q60.out, n15)
						if r17 then
							q60.phase = "back"
							q60.back = q45.newBack(q60.position, q60.out.forward, k7[6])
						end
					elseif q60.phase == "back" then
						local q25 = k53(k7[3])
						if q25 then
							local r17
							q60.position, r17 = q45.back(q60.back, q45.catchPoint(q25), n15)
							if r17 then
								q60.phase = "held"
							end
						end
					end
				end
			end
		end
	elseif k39 == "ShurikenReelVFX" and (q37 == "Throw" or q37 == "ThrowAt") and t40.Rig then
		local p23 = t40.Rig.frame(k7[3], "Left Arm")
		local q25 = k53(k7[3])
		p23 = p23 or (q25 and q25.CFrame)
		if p23 and r41(k7[4]) then
			local t43 = (p23 * CFrame.new(Vector3.new(-0.12, -0.48, 1.02) + Vector3.new(0, 0, (k7[4] - 1) * 0.11))).Position
			local q24 = k7[5]
			local r5 = Vector3.zero
			local k17 = if q37 == "Throw" then k7[6] else k7[7]
			if q37 == "Throw" and typeof(q24) == "Instance" then
				q24 = t40.Rig.part(q24, "Torso") or k53(q24)
				if q24 then
					local q16 = q24.Position - t43
					local p58 = q16.Magnitude > 0.1 and q16.Unit:Cross(Vector3.yAxis) or Vector3.xAxis
					r5 = (if p58.Magnitude > 0.01 then p58.Unit else Vector3.xAxis) * (({-1.4, 1.4, 0})[k7[4]] or 0)
				end
			end
			p = v49.Targeted(k7[3], k7[4], t59, t43, q24, math.max(if type(k17) == "number" then k17 else 0.2, 0.03), r5, t41, q56, v60)
		end
	elseif k39 == "BlackHuntsmanAbsolutionVFX" and q37 == "Launch" and type(k7[4]) == "table" then
		local m14 = k7[4]
		if typeof(m14.start) == "Vector3" and typeof(m14.bend1) == "Vector3" and typeof(m14.bend2) == "Vector3" then
			local p34 = if type(m14.flight) == "number" then m14.flight else 0.8
			p = n34(k7, t59, if r41(m14.at) then m14.at else t41, m14.start, m14.bend1 - m14.start, 1, p34, t41, q56, m14.at)
			if p then
				p.Mode = "Sampled"
				p.Sample = function(m)
					local v1 = math.clamp(m / p34, 0, 1)
					local t62 = if v1 < 0.46 then (1 - (1 - v1 / 0.46) ^ 2) * 0.42 elseif v1 < 0.68 then ((v1 - 0.46) / 0.22) ^ 2 * 0.07 + 0.42 else ((v1 - 0.68) / 0.32) ^ 2.3 * 0.51 + 0.49
					local q25 = typeof(m14.target) == "Instance" and k53(m14.target)
					local q24 = if q25 then q25.Position else (if typeof(m14.point) == "Vector3" then m14.point else m14.start)
					return m14.start * (1 - t62) ^ 3 + m14.bend1 * (3 * (1 - t62) ^ 2 * t62) + (q24 + m14.bend2) * (3 * (1 - t62) * t62 ^ 2) + q24 * t62 ^ 3
				end
			end
		end
	end
	return p
end

function p59.Update(k39, k7: {[number]: any}, p, t41, q56, t40)
	if k39 == "NoteVFX" and k7[2] == "Seek" and t40.Instruments then
		v49.Advance(p, math.max(t41 - p.Started, 0))
		local q25 = typeof(k7[5]) == "Instance" and k53(k7[5])
		local k47 = v49.Position(p, math.max(t41 - p.Started, 0))
		p.State = {clock = math.max(t41 - p.Started, 0), position = k47, direction = if p.State then p.State.direction else p.Velocity.Unit}
		local k60 = t40.Instruments.Projectile.STEP
		p.Mode = "Stepped"
		p.Step = function(q60, n15)
			if q25 and q25.Parent and r41(k7[6]) then
				local q16 = q25.Position - q60.position
				q16 = Vector3.new(q16.X, 0, q16.Z)
				if q16.Magnitude > 0.1 then
					q60.direction = q60.direction:Lerp(q16.Unit, 1 - (1 - math.clamp(k7[6] * k60, 0, 1)) ^ (n15 / k60))
					if q60.direction.Magnitude > 0.01 then
						q60.direction = q60.direction.Unit
					end
				end
			end
			q60.position += q60.direction * p.Velocity.Magnitude * n15
		end
	elseif k39 == "EchoVFX" and k7[2] == "Bounce" and typeof(k7[4]) == "Vector3" and typeof(k7[5]) == "Vector3" and r41(k7[7]) and k7[7] > p.Started + q56 - t41 then
		p.Origin = k7[4]
		p.Velocity = k7[5] * p.Velocity.Magnitude
		p.Started = t41 - math.max(q56 - k7[7], 0)
		p.Life = p.Expires - p.Started
		if r41(k7[6]) then
			p.HitSize = Vector3.new(k7[6] * 2, 0.6, k7[6] * 2)
		end
		p.Sent = false
	elseif k39 == "SamsaraWheelVFX" and k7[2] == "Turn" then
		v49.Advance(p, math.max(t41 - p.Started, 0))
		if p.State.phase == "out" then
			if typeof(k7[4]) == "Vector3" and (k7[4] - p.State.position).Magnitude <= 12 then
				p.State.position = k7[4]
			end
			if typeof(k7[5]) == "Vector3" then
				p.State.out.forward = p.Path.flat(k7[5]) or p.State.out.forward
			end
			p.State.phase = "back"
			p.State.back = p.Path.newBack(p.State.position, p.State.out.forward, p.Rate)
			p.Sent = false
		end
	end
end

function p59.Hint(k39, k7: {[number]: any}, t41, q56, v60)
	local n62 = k7[3]
	local t59 = nil
	local v3 = nil
	local q68 = nil
	local r32 = nil
	local t60 = "Native contact (reactive)"
	local m = if r41(v60) then math.max(q56 - v60, 0) else 0
	if m > 1 then
		return nil
	end
	local p64 = p59.Timed[k39]
	if p64 and k7[2] == p64.Method then
		local q15 = nil
		if p64.Field then
			q15 = type(k7[4]) == "table" and k7[4][p64.Field]
		else
			q15 = if type(k7[4]) == "number" then k7[4] else p64.Delay
		end
		if r41(q15) and q15 >= 0 then
			t59 = p64.Skill
			v3 = t41 - m + q15
			t60 = "Native skill timing candidate"
		end
	elseif k39 == "SereneDanceVFX" and k7[2] == "Strike" and r41(k7[5]) and k7[5] >= 0 then
		t59 = "FallingDragon"
		q68 = k7[4]
		v3 = t41 - m + k7[5]
		t60 = "Native dragon arrival candidate"
	elseif k39 == "IronGospelVFX" and k7[2] == "Summon" and r41(k7[6]) then
		t59 = "IronGospel"
		r32 = k7[3]
		n62 = k7[4]
		q68 = k7[5]
		v3 = t41 + k7[6] - q56
		t60 = "Native coffin close time"
	elseif k39 == "WritheVFX" and k7[2] == "Cast" and r41(k7[4]) and k7[4] >= 0 then
		t59 = "Writhe"
		v3 = t41 - m + k7[4]
		t60 = "Native Writhe slam clock candidate"
	elseif k39 == "SeventyTwoTransformationsVFX" and k7[2] == "Cast" and r41(k7[4]) and k7[4] >= 0 then
		t59 = "SeventyTwoTransformations"
		v3 = t41 - m + k7[4]
		t60 = "Native arm slam clock candidate"
	elseif k39 == "DragonFistVFX" and k7[2] == "Unleash" and (k7[4] == "Fist" or k7[4] == "Uppercut") then
		t59 = "DragonFist"
		v3 = t41 - m + (if r41(k7[5]) then math.clamp(k7[5], 0.05, 1) else 0.35)
		t60 = "Native dragon unleash clock candidate"
	elseif k39 == "LanceVFX" and k7[2] == "Fire" and m <= 0.025 and typeof(k7[4]) == "Vector3" and typeof(k7[5]) == "Vector3" and k7[5].Magnitude > 0.01 then
		t59 = "SonicLance"
		v3 = t41 - m
	elseif p59.Reactive[k39] and p59.Reactive[k39][k7[2]] and m <= 0.025 then
		if k39 == "CoatedSlashVFX" and typeof(k7[5]) == "Instance" then
			return nil
		end
		t59 = p59.Reactive[k39][k7[2]]
		v3 = t41 - m
	end
	if not v3 or v3 < t41 - 0.025 or typeof(n62) ~= "Instance" or not n62:IsA("Model") then
		return nil
	end
	local p = {Target = n62, Skill = t59, Key = r32, Effect = k39, Hits = {v3}, Expires = v3 + 0.5, Cue = true, Multi = true, Active = true, Consumed = {}, Victim = q68, Data = {Name = t59, Kind = "Skill"}, TimingSource = t60, Predictive = t60 ~= "Native contact (reactive)"}
	p.Radial = t59 == "Writhe"
	if t59 == "SonicLance" then
		p.BeamFrom = k7[4]
		p.BeamTo = k7[4] + k7[5] * (if type(k7[6]) == "number" then k7[6] else 190)
		p.BeamWidth = if type(k7[7]) == "number" then k7[7] else 6
	end
	return p
end

function p59.Routes(t59)
	local t54 = {}
	if p59.AnimationProfiles[t59] then
		table.insert(t54, "Animation: " .. p59.AnimationProfiles[t59].Source .. " (visual candidate)")
	end
	for k18, k39 in p59.ProjectileEffects do
		if k39 == t59 or (k18 == "CelestialDartVFX" and t59 == "DartToss") or (k18 == "HeartPathVFX" and t59 == "GlassSwords") or (k18 == "SamsaraWheelVFX" and t59 == "SamsaraWheel") or (k18 == "NoteVFX" and (t59 == "TrumpetBlast" or t59 == "OcarinaNotes" or t59 == "BrassBarrage")) then
			table.insert(t54, k18 .. ": projectile")
		end
	end
	for v32, k39 in p59.Carriers do
		if k39 == t59 then
			table.insert(t54, "SkillCarrier: " .. v32)
		end
	end
	for k18, n37 in p59.Reactive do
		for q37, k39 in n37 do
			if k39 == t59 then
				table.insert(t54, k18 .. "." .. q37 .. ": reactive")
			end
		end
	end
	for k18, m14 in p59.Timed do
		if m14.Skill == t59 then
			table.insert(t54, k18 .. "." .. m14.Method .. ": timing")
		end
	end
	if t59 == "IronGospel" then
		table.insert(t54, "IronGospelVFX.Summon: targeted timing")
	elseif t59 == "SonicLance" then
		table.insert(t54, "LanceVFX.Fire: reactive beam")
	elseif t59 == "RedLine" then
		table.insert(t54, "RedLineVFX.Play: timing")
	elseif t59 == "Marksmen" then
		table.insert(t54, "ArrowVFX: projectile")
	elseif t59 == "VanishingFollowup" then
		table.insert(t54, "ArrowVFX: projectile phase")
	elseif t59 == "FallingDragon" then
		table.insert(t54, "SereneDanceVFX.Strike: targeted timing")
	elseif t59 == "SpiritFire" then
		table.insert(t54, "SpiritFireVFX.Launch: physical projectile")
	elseif t59 == "Writhe" then
		table.insert(t54, "WritheVFX.Cast: slam clock candidate")
	elseif t59 == "SeventyTwoTransformations" then
		table.insert(t54, "SeventyTwoTransformationsVFX.Cast: arm slam clock candidate")
	elseif t59 == "DragonFist" then
		table.insert(t54, "DragonFistVFX.Unleash: first contact clock candidate")
	end
	table.sort(t54)
	return t54
end

return p59

end)()

local q26 = (function()
local q26 = {}

function q26.Step(t40, v51, n9, t41)
	if not n9 or not n9.Parent then
		return false
	end
	for v71, p in v51(t40.Charge) do
		if type(p) ~= "table" or p.character ~= n9 or type(p.began) ~= "number" or type(p.rate) ~= "number" then
			continue
		end
		if p.rate <= 0 or not p.confirmed or not p.presented or p.done or p.released or p.queued then
			return false
		end
		local t27 = (t41 - p.began) * p.rate
		if t27 >= (t40.Config.PERFECT_START + t40.Config.PERFECT_END) / 2 and t27 <= t40.Config.PERFECT_END then
			p.queued = true
			return true, t27
		end
		return false
	end
	return false
end

return q26

end)()

local m17 = (function()
local m17 = {}
local k54 = {RunicStone = true, RunicStoneCommon = true, RunicStoneUncommon = true, RunicStoneRare = true, RunicStoneLegendary = true, CommonRunicStone = true, UncommonRunicStone = true, RareRunicStone = true, LegendaryRunicStone = true, ["Common Runic Stone"] = true, ["Uncommon Runic Stone"] = true, ["Rare Runic Stone"] = true, ["Legendary Runic Stone"] = true}

function m17.DisplayName(k39)
	if k54[k39] then
		return "Runic Stone"
	end
	return k39
end

function m17.RarityIndex(t26)
	local p30 = {}
	for v71, k19 in {t26.Trinkets or {}, t26.Plants or {}} do
		for r32, m19 in k19 do
			if type(m19.rarity) == "string" then
				p30[r32] = m19.rarity
				local k39 = m17.DisplayName(m19.name or r32)
				p30[k39] = if p30[k39] and p30[k39] ~= m19.rarity then "Unknown" else m19.rarity
			end
		end
	end
	return p30
end

function m17.Rarity(k53, k39, p30)
	local n50 = k53:GetAttribute("Rarity")
	if type(n50) == "string" and n50 ~= "" then
		return n50
	end
	return p30[k53:GetAttribute("ItemName") or k53.Name] or p30[k39] or "Unknown"
end

function m17.Bounds(r8, p23, k58)
	if r8.ViewportSize.X <= 0 or r8.ViewportSize.Y <= 0 then
		return nil
	end
	local p47 = r8:WorldToViewportPoint(p23.Position)
	if p47.Z <= 0.5 or p47 ~= p47 then
		return nil
	end
	local m41 = r8.CFrame.UpVector * k58.Y * 1.5
	local q65 = r8:WorldToViewportPoint(p23.Position + m41)
	local k6 = r8:WorldToViewportPoint(p23.Position - m41)
	local k26 = math.min(math.max(math.abs(k6.Y - q65.Y), 8), 240, r8.ViewportSize.Y * 0.4, r8.ViewportSize.X * 0.4 / 0.55)
	local m6 = Vector2.new(k26 * 0.55, k26)
	local k47 = Vector2.new(p47.X - m6.X / 2, p47.Y - m6.Y / 2)
	if k47.X + m6.X < 0 or k47.Y + m6.Y < 0 or k47.X > r8.ViewportSize.X or k47.Y > r8.ViewportSize.Y then
		return nil
	end
	return k47, m6
end

function m17.ModelSignature(v41)
	local p45 = {}
	local t33 = 0
	local m15 = v41:GetDescendants()
	if v41:IsA("BasePart") then
		table.insert(m15, v41)
	end
	for v71, r45 in m15 do
		if r45:IsA("BasePart") and r45.Transparency < 1 then
			table.insert(p45, r45)
			t33 = math.max(t33, r45.Size.Magnitude)
		end
	end
	if t33 == 0 then
		return nil
	end
	local t58 = {}
	for v71, r45 in p45 do
		local p37 = r45:FindFirstChildOfClass("SpecialMesh")
		local m57 = if r45:IsA("MeshPart") then "Mesh:" .. r45.MeshId elseif p37 then "Mesh:" .. p37.MeshId .. ":" .. p37.MeshType.Name elseif r45:IsA("Part") then r45.Shape.Name else r45.ClassName
		local v63 = if r45:IsA("MeshPart") then r45.TextureID elseif p37 then p37.TextureId else ""
		local v2 = r45:FindFirstChildOfClass("SurfaceAppearance")
		if v2 then
			v63 ..= ":" .. v2.ColorMap .. ":" .. v2.MetalnessMap .. ":" .. v2.NormalMap .. ":" .. v2.RoughnessMap
		end
		if p37 then
			v63 ..= string.format(":%.2f:%.2f:%.2f:%.2f:%.2f:%.2f", p37.Scale.X / t33, p37.Scale.Y / t33, p37.Scale.Z / t33, p37.VertexColor.X, p37.VertexColor.Y, p37.VertexColor.Z)
		end
		table.insert(t58, string.format("%s|%s|%s|%s|%.2f:%.2f:%.2f", m57, v63, r45.Color:ToHex(), r45.Material.Name, r45.Size.X / t33, r45.Size.Y / t33, r45.Size.Z / t33))
	end
	table.sort(t58)
	return table.concat(t58, ";")
end

function m17.ItemModels(r61, t26)
	local q38 = {Names = {}, Shapes = {}}
	local p3 = r61:FindFirstChild("Assets")
	local k31 = p3 and p3:FindFirstChild("Items")
	local n31 = r61:FindFirstChild("ItemModels")
	for v71, q22 in {k31, n31} do
		if q22 then
			for v71, r9 in {"Trinkets", "Ingredients"} do
				local r58 = q22:FindFirstChild(r9)
				if not r58 then
					continue
				end
				for v71, p38 in r58:GetChildren() do
					local m19 = t26.Trinkets and t26.Trinkets[p38.Name] or t26.Plants and t26.Plants[p38.Name]
					local k39 = m17.DisplayName(if m19 and m19.name then m19.name else p38.Name)
					q38.Names[p38.Name] = k39
					local n58 = m17.ModelSignature(p38)
					if n58 then
						if q38.Shapes[n58] ~= nil and q38.Shapes[n58] ~= k39 then
							q38.Shapes[n58] = false
						else
							q38.Shapes[n58] = k39
						end
					end
				end
			end
		end
	end
	return q38
end

function m17.ModelName(v41, q38)
	local k39 = nil
	local p62 = false
	local n53 = false
	local m15 = v41:GetDescendants()
	if v41:IsA("BasePart") then
		table.insert(m15, v41)
	end
	for v71, t10 in m15 do
		if t10:IsA("Model") and q38.Names[t10.Name] then
			if k39 and k39 ~= q38.Names[t10.Name] then
				return nil
			end
			k39 = q38.Names[t10.Name]
		end
		local p37 = if t10:IsA("MeshPart") then t10.MeshId elseif t10:IsA("SpecialMesh") then t10.MeshId else nil
		if p37 then
			local k29 = p37:match("%d+$")
			p62 = p62 or k29 == "72602156158504"
			n53 = n53 or k29 == "78997255360194"
		end
	end
	if p62 and n53 then
		return "Runic Stone"
	end
	if k39 then
		return k39
	end
	local n58 = m17.ModelSignature(v41)
	return n58 and q38.Shapes[n58] or nil
end

function m17.Item(v41, q11, t26, v38)
	local k53 = v41
	while k53 and k53 ~= workspace do
		if q11:HasTag(k53, "EchoOrb") then
			return k53, "Echo Orb"
		end
		local t45 = k53.Parent
		local m25 = t45 and t45.Name == "Harvest" and t45.Parent == workspace
		local q17 = t45 and t45.Name == "Dropped" and t45.Parent and t45.Parent.Name == "World" and t45.Parent.Parent == workspace
		local v32 = k53:GetAttribute("Type")
		local r36 = k53:GetAttribute("Interactable") and ({Sack = true, Chest = true, Sen = true, Coin = true, Trinket = true, DroppedItem = true})[v32]
		if (m25 or q17 or r36) and (k53:IsA("Model") or k53:IsA("BasePart") or k53:IsA("Tool")) then
			local k39 = tostring(k53:GetAttribute("ItemName") or k53:GetAttribute("DisplayName") or k53.Name)
			local m19 = t26.Trinkets and t26.Trinkets[k39] or t26.Plants and t26.Plants[k39]
			if m19 and m19.name then
				return k53, m17.DisplayName(m19.name)
			elseif k39 == "Sen" then
				return k53, "Coins"
			elseif v38 and not (k53:GetAttribute("ItemName") or k53:GetAttribute("DisplayName")) then
				return k53, v38
			elseif tonumber(k39) or (#k39 >= 16 and k39:match("^%{?[%x%-]+%}?$")) or k39:match("^[Uu][Ii][Dd][_:]?") or k39 == "Model" or k39 == "Part" or k39 == "MeshPart" then
				return k53, v38 or (if v32 == "Chest" or v32 == "Sack" then v32 else "Trinket")
			end
			return k53, m17.DisplayName(k39)
		end
		k53 = t45
	end
	return nil
end

local function q1(v41)
	if v41:IsA("BasePart") then
		return v41
	end
	return v41:FindFirstChildWhichIsA("BasePart", true)
end

local function p63(t45, k39)
	local k32 = Instance.new("TextLabel")
	k32.Name = k39
	k32.BackgroundTransparency = 1
	k32.BorderSizePixel = 0
	k32.FontFace = Font.new("rbxasset://fonts/families/RobotoMono.json", Enum.FontWeight.Regular)
	k32.TextSize = 13
	k32.TextColor3 = Color3.fromRGB(235, 238, 245)
	k32.TextStrokeColor3 = Color3.new(0, 0, 0)
	k32.TextStrokeTransparency = 0.15
	k32.Parent = t45
	return k32
end

function m17.Create(q57, v12, m35)
	local r47 = game:GetService("Players")
	local q11 = game:GetService("CollectionService")
	local n54 = game:GetService("RunService")
	local n38 = game:GetService("ReplicatedStorage").Dictionaries:FindFirstChild("Harvestables")
	local t26 = if n38 then require(n38) else {}
	local q50 = m17.RarityIndex(t26)
	local r25 = Instance.new("ScreenGui")
	r25.Name = "JBGESP"
	r25.IgnoreGuiInset = true
	r25.ScreenInsets = Enum.ScreenInsets.None
	r25.ResetOnSpawn = false
	r25.DisplayOrder = 140
	r25.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	r25.Parent = m35:WaitForChild("PlayerGui")
	local k9 = {}
	local k31 = {}
	local q38 = {Names = {}, Shapes = {}}
	local m46 = {}
	local q53 = {}

	local function q41(v41)
		local n9 = if v41:IsA("Humanoid") then v41.Parent elseif v41:IsA("Model") then v41 else nil
		if n9 and n9:IsA("Model") and n9 ~= m35.Character then
			local q29 = n9:FindFirstChildOfClass("Humanoid")
			local k46 = r47:GetPlayerFromCharacter(n9)
			local v32 = if k46 then "PlayerESP" elseif n9:GetAttribute("MobType") then "MobESP" else nil
			if q29 and v32 and q57[v32] then
				local t52 = k9[n9]
				if not t52 then
					local t7 = Instance.new("Frame")
					t7.Name = "CharacterBox"
					t7.BackgroundTransparency = 1
					t7.BorderSizePixel = 0
					t7.Visible = false
					t7.Parent = r25
					local k57 = Instance.new("UIStroke")
					k57.Thickness = 3
					k57.Color = Color3.new(0, 0, 0)
					k57.Transparency = 0.25
					k57.Parent = t7
					local v43 = Instance.new("Frame")
					v43.Name = "Outline"
					v43.Size = UDim2.fromScale(1, 1)
					v43.BackgroundTransparency = 1
					v43.BorderSizePixel = 0
					v43.Parent = t7
					local v61 = Instance.new("UIStroke")
					v61.Thickness = 1
					v61.Color = if k46 then Color3.fromRGB(165, 190, 255) else Color3.fromRGB(255, 180, 110)
					v61.Parent = v43
					local k39 = p63(t7, "Name")
					k39.AnchorPoint = Vector2.new(0.5, 0)
					k39.Position = UDim2.new(0.5, 0, 1, 4)
					k39.Size = UDim2.fromOffset(200, 19)
					local v26 = Instance.new("Frame")
					v26.Name = "Health"
					v26.AnchorPoint = Vector2.new(0.5, 1)
					v26.Position = UDim2.fromOffset(0, -6)
					v26.BackgroundColor3 = Color3.fromRGB(30, 12, 16)
					v26.BorderColor3 = Color3.new(0, 0, 0)
					v26.Parent = t7
					local q21 = Instance.new("Frame")
					q21.Name = "Fill"
					q21.BorderSizePixel = 0
					q21.BackgroundColor3 = Color3.fromRGB(235, 55, 65)
					q21.Size = UDim2.fromScale(1, 1)
					q21.Parent = v26
					local p41 = p63(t7, "NumericalHP")
					p41.AnchorPoint = Vector2.new(0.5, 1)
					p41.Size = UDim2.fromOffset(180, 17)
					p41.TextColor3 = Color3.fromRGB(235, 55, 65)
					local m16 = p63(t7, "Distance")
					m16.AnchorPoint = Vector2.new(0.5, 0)
					m16.Size = UDim2.fromOffset(120, 17)
					t52 = {Box = t7, Name = k39, Health = v26, Fill = q21, NumericalHP = p41, Distance = m16}
					k9[n9] = t52
				end
				t52.Humanoid = q29
				t52.Player = k46
				t52.Kind = v32
			end
		end
		if q57.TrinketESP then
			local k53, k39 = m17.Item(v41, q11, t26)
			if k53 and not k31[k53] then
				local r45 = q1(k53)
				if r45 then
					local p5 = Instance.new("BillboardGui")
					p5.Name = "ItemMarker"
					p5.Adornee = r45
					p5.AlwaysOnTop = true
					p5.MaxDistance = 0
					p5.Size = UDim2.fromOffset(200, 24)
					p5.StudsOffsetWorldSpace = Vector3.new(0, 1.8, 0)
					p5.Parent = r25
					local k32 = p63(p5, "Name")
					k32.Size = UDim2.fromScale(1, 1)
					k32.Text = k39
					k32.TextColor3 = if k39 == "Echo Orb" then Color3.fromRGB(255, 65, 65) else Color3.fromRGB(255, 220, 135)
					k31[k53] = {Gui = p5, Label = k32, ModelDirty = true}
				end
			end
			if k53 and k31[k53] then
				k31[k53].ModelDirty = true
			end
		end
	end

	function q53.Refresh()
		if q57.TrinketESP then
			q38 = m17.ItemModels(game:GetService("ReplicatedStorage"), t26)
		end
		for n9, t52 in k9 do
			if not q57[t52.Kind] then
				t52.Box:Destroy()
				k9[n9] = nil
			end
		end
		if not q57.TrinketESP then
			for k53, t52 in k31 do
				t52.Gui:Destroy()
				k31[k53] = nil
			end
		end
		if q57.PlayerESP or q57.MobESP or q57.TrinketESP then
			for v71, v41 in workspace:GetDescendants() do
				q41(v41)
			end
		end
	end

	function q53.GetItemNames()
		local m39 = {["Echo Orb"] = true, Coins = true}
		for v71, k19 in {t26.Trinkets or {}, t26.Plants or {}} do
			for r32, m19 in k19 do
				m39[m17.DisplayName(m19.name or r32)] = true
			end
		end
		for v71, k39 in q38.Names do
			m39[k39] = true
		end
		for v71, t52 in k31 do
			m39[t52.Label.Text] = true
		end
		local m34 = {}
		for k39 in m39 do
			table.insert(m34, k39)
		end
		table.sort(m34)
		return m34
	end

	function q53.GetRarities()
		local m34 = {"Common", "Uncommon", "Rare", "Legendary", "Mythic", "Unknown"}
		for v71, n50 in q50 do
			if not table.find(m34, n50) then
				table.insert(m34, n50)
			end
		end
		for k53 in k31 do
			local n50 = m17.Rarity(k53, "", q50)
			if not table.find(m34, n50) then
				table.insert(m34, n50)
			end
		end
		return m34
	end

	v12(workspace.DescendantAdded, q41)
	v12(workspace.DescendantRemoving, function(v41)
		local k53 = m17.Item(v41, q11, t26)
		if k53 and k31[k53] then
			k31[k53].ModelDirty = true
		end
		if k9[v41] then
			k9[v41].Box:Destroy()
			k9[v41] = nil
		end
		if k31[v41] then
			k31[v41].Gui:Destroy()
			k31[v41] = nil
		end
	end)
	for v71, q62 in {"EchoOrb", "Interactable"} do
		v12(q11:GetInstanceAddedSignal(q62), q41)
		v12(q11:GetInstanceRemovedSignal(q62), function(v41)
			local k53 = m17.Item(v41, q11, t26)
			if k31[v41] and k53 ~= v41 then
				k31[v41].Gui:Destroy()
				k31[v41] = nil
			end
		end)
	end
	local function k69(k46)
		m46[k46] = k46.CharacterAdded:Connect(q41)
	end
	v12(r47.PlayerAdded, k69)
	for v71, k46 in r47:GetPlayers() do
		k69(k46)
	end
	v12(r47.PlayerRemoving, function(k46)
		if m46[k46] then
			m46[k46]:Disconnect()
			m46[k46] = nil
		end
		for n9, t52 in k9 do
			if t52.Player == k46 then
				t52.Box:Destroy()
				k9[n9] = nil
			end
		end
	end)
	n54:BindToRenderStep("JBGESP", Enum.RenderPriority.Last.Value + 1, function()
		local r8 = workspace.CurrentCamera
		if not r8 then
			for v71, t52 in k9 do
				t52.Box.Visible = false
			end
			return
		end
		local n35 = m35.Character
		local k35 = n35 and n35:FindFirstChild("HumanoidRootPart")
		for n9, t52 in k9 do
			t52.Box.Visible = false
			if n9 ~= m35.Character and t52.Humanoid.Parent == n9 and t52.Humanoid.Health > 0 and q57[t52.Kind] and (not t52.Player or t52.Player.Character == n9) and n9:FindFirstChild("HumanoidRootPart") then
				local q25 = n9.HumanoidRootPart
				local k47, m6 = m17.Bounds(r8, q25.CFrame, q25.Size)
				if k47 then
					t52.Box.Position = UDim2.fromOffset(k47.X, k47.Y)
					t52.Box.Size = UDim2.fromOffset(m6.X, m6.Y)
					t52.Box.Visible = true
					local v32 = if t52.Player then "Player" else "Mob"
					t52.Name.Visible = q57[v32 .. "Nametag"]
					t52.Name.Text = if t52.Player then t52.Player.Name elseif t52.Humanoid.DisplayName ~= "" then t52.Humanoid.DisplayName else n9.Name
					t52.Health.Visible = q57[v32 .. "HealthBar"] and t52.Humanoid.MaxHealth > 0
					t52.Health.Position = UDim2.new(0.5, 0, 0, -6)
					t52.Health.Size = UDim2.fromOffset(math.clamp(m6.X, 36, 76), 4)
					t52.Fill.Size = UDim2.fromScale(if t52.Humanoid.MaxHealth > 0 then math.clamp(t52.Humanoid.Health / t52.Humanoid.MaxHealth, 0, 1) else 0, 1)
					t52.NumericalHP.Visible = q57[v32 .. "NumericalHP"]
					t52.NumericalHP.Text = string.format("%.0f / %.0f HP", t52.Humanoid.Health, t52.Humanoid.MaxHealth)
					t52.NumericalHP.Position = UDim2.new(0.5, 0, 0, if t52.Health.Visible then -12 else -4)
					t52.Distance.Visible = q57[v32 .. "Distance"] and k35 ~= nil
					t52.Distance.Position = UDim2.new(0.5, 0, 1, if t52.Name.Visible then 23 else 4)
					if k35 then
						t52.Distance.Text = string.format("%.0f m", (k35.CFrame.Position - q25.CFrame.Position).Magnitude * 0.28)
					end
				end
			end
		end
		for k53, t52 in k31 do
			if t52.ModelDirty then
				t52.ModelName = m17.ModelName(k53, q38)
				t52.ModelDirty = false
			end
			local q31, k39 = m17.Item(k53, q11, t26, t52.ModelName)
			if q31 ~= k53 or not k53:IsDescendantOf(workspace) then
				t52.Gui:Destroy()
				k31[k53] = nil
			else
				t52.Gui.Adornee = q1(k53)
				t52.Gui.Enabled = q57.TrinketESP and q57.SelectedTrinkets[k39] == true and not q57.HiddenRarities[m17.Rarity(k53, k39, q50)] and t52.Gui.Adornee ~= nil
				t52.Label.Text = k39
				t52.Label.TextColor3 = if k39 == "Echo Orb" then Color3.fromRGB(255, 65, 65) else Color3.fromRGB(255, 220, 135)
			end
		end
	end)
	function q53.Destroy()
		n54:UnbindFromRenderStep("JBGESP")
		for k46, q12 in m46 do
			q12:Disconnect()
			m46[k46] = nil
		end
		r25:Destroy()
		table.clear(k9)
		table.clear(k31)
	end
	q53.Refresh()
	return q53
end

return m17

end)()

local p12 = (function()
local p12 = {}

function p12.Create(k46, n23, q57, r29, v21)
	local p61 = {Available = type(v21.Read) == "function" and type(v21.Write) == "function" and type(v21.Exists) == "function"}
	if not p61.Available then
		return p61
	end
	p61.Path = "JBG_HUB_" .. tostring(n23) .. "_" .. tostring(k46.UserId) .. ".json"
	function p61.Load()
		if not v21.Exists(p61.Path) then
			return
		end
		local m14 = r29:JSONDecode(v21.Read(p61.Path))
		if type(m14) ~= "table" then
			return
		end
		for k39, t68 in q57 do
			if type(m14[k39]) == type(t68) and (type(t68) == "boolean" or type(t68) == "number" or type(t68) == "string") then
				q57[k39] = m14[k39]
			elseif (k39 == "SelectedTrinkets" or k39 == "HiddenRarities") and type(m14[k39]) == "table" then
				for r32, r56 in m14[k39] do
					if type(r32) == "string" and r56 == true then
						q57[k39][r32] = true
					end
				end
			elseif k39 == "WindowPosition" and type(m14[k39]) == "table" then
				local k47 = m14[k39]
				if #k47 == 4 then
					local m67 = true
					for v71, r41 in k47 do
						m67 = m67 and type(r41) == "number" and r41 == r41 and math.abs(r41) < 100000
					end
					if m67 then
						q57.WindowPosition = k47
					end
				end
			end
		end
	end
	function p61.Save()
		local m14 = {}
		for k39, t68 in q57 do
			if type(t68) == "boolean" or type(t68) == "number" or type(t68) == "string" or k39 == "SelectedTrinkets" or k39 == "HiddenRarities" or k39 == "WindowPosition" then
				m14[k39] = t68
			end
		end
		v21.Write(p61.Path, r29:JSONEncode(m14))
	end
	return p61
end

return p12

end)()

local k70 = (function()
local k70 = {}

function k70.Foundry(n70, t41)
	local p7 = n70:GetAttribute("FoundryBreached") == true
	if p7 then
		return "Foundry: Being Breached", true
	end
	local q42 = n70:GetAttribute("FoundryOpensAt")
	if type(q42) == "number" then
		local v52 = math.max(math.ceil(q42 - t41), 0)
		if v52 > 0 then
			return string.format("Foundry: %02d:%02d", v52 // 60, v52 % 60), false
		end
		return "Foundry: Ready", false
	end
	if n70:GetAttribute("FoundryReady") == true then
		return "Foundry: Ready", false
	end
	return "Foundry: Unavailable", false
end

return k70

end)()

local p48 = (function()
local p48 = {}
local m39 = {GiftBox = true, FineGiftBox = true, LegendaryGiftBox = true, CommonPresent = true, UncommonPresent = true, RarePresent = true, LegendaryPresent = true, MythicPresent = true, ["Gift Box"] = true, ["Fine Gift Box"] = true, ["Legendary Gift Box"] = true, ["Common Present"] = true, ["Uncommon Present"] = true, ["Rare Present"] = true, ["Legendary Present"] = true, ["Mythic Present"] = true}

function p48.IsPresent(p65)
	return p65:IsA("Tool") and not p65:GetAttribute("WeaponName") and not p65:GetAttribute("SkillName") and m39[p65:GetAttribute("ItemName") or p65.Name] == true
end

function p48.Create(k46, t36, m60)
	local p42 = {}
	local m45 = nil
	local v48 = nil
	local n9 = nil
	local n40 = 0
	function p42.Reset()
		if n9 and k46.Character == n9 and v48 and v48.Parent == k46:FindFirstChildOfClass("Backpack") then
			local t27 = n9:FindFirstChildOfClass("Tool")
			local q29 = n9:FindFirstChildOfClass("Humanoid")
			if q29 and (not t27 or p48.IsPresent(t27)) then
				q29:EquipTool(v48)
			end
		end
		m45 = nil
		v48 = nil
		n9 = nil
	end
	function p42.Step(t41, p1)
		if not p1 then
			return
		end
		if k46.Character ~= n9 then
			m45 = nil
			v48 = nil
			n9 = k46.Character
		end
		local q29 = n9 and n9:FindFirstChildOfClass("Humanoid")
		local m4 = k46:FindFirstChildOfClass("Backpack")
		if not q29 or q29.Health <= 0 or not m4 or n9:GetAttribute("Knocked") then
			return
		end
		if m45 then
			if not m45.Tool:IsDescendantOf(k46) and not m45.Tool:IsDescendantOf(n9) or (m45.Tool:GetAttribute("Quantity") or 1) < m45.Quantity then
				t36("Present consumed · " .. m45.Name)
				m45 = nil
				n40 = t41 + 0.5
			elseif t41 - m45.At >= 8 then
				t36("Presents paused · no inventory change after opening " .. m45.Name)
				m60()
				return
			else
				return
			end
		end
		if t41 < n40 then
			return
		end
		local t27 = n9:FindFirstChildOfClass("Tool")
		local r48 = if t27 and p48.IsPresent(t27) then t27 else nil
		if not r48 then
			for v71, p65 in m4:GetChildren() do
				if p48.IsPresent(p65) then
					r48 = p65
					break
				end
			end
		end
		if not r48 then
			p42.Reset()
			n40 = t41 + 1
			return
		end
		if t27 and not p48.IsPresent(t27) then
			if v48 and v48 ~= t27 then
				m60()
				return
			end
			v48 = t27
		end
		if r48.Parent ~= n9 then
			q29:EquipTool(r48)
			n40 = t41 + 0.25
			return
		end
		if not r48.Enabled then
			return
		end
		m45 = {Tool = r48, Quantity = r48:GetAttribute("Quantity") or 1, Name = r48:GetAttribute("ItemName") or r48.Name, At = t41}
		r48:Activate()
		r48:Deactivate()
		t36("Opening present · " .. m45.Name)
	end
	return p42
end

return p48

end)()

local q2 = (function()
return {
	Encoded = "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3gwANa83lgwAcQAAAADexRcYAHEAAAAA3CgySAD1DCDcVbsA2KY7QC9Ou+piK70AAIA0QC9Ou2T0YgwA8QA4xB6+Gm4bPRv9lD3ULWgYAPEMAGi1uUFJLb60loA913j3PelELb4vUEU9DObODADyHVxe3j0iMb49imAJvlxe3j1e/y493u7yve9j3j18OR49AAAAAFxe3j0g9rA8+ADxAoA0MANoPXju8L1wfCI8eKbFSADxBG4R8Dz4ECY+6UQtvmog+zwgzR8MALHitgw9YbIOPkiiepAAxHivHTzpRC2+xE1ePTAAsVxe3j2w7/E9AZiaCAH1APgQJj54wCG872PePV9CmoQAMUHJYAwA8QAAAIA0JNzPPQnSIr4PIb14APIb4PyfvABQNjf4ECY+7YBrvbjyyD02FSY+ACzzuQAAgDSWWNI9R0hqvVxeUAVxAAAAAFHuS4QAEtLZAA04BRMDGAAEt0UTAEAECKgWD7AQNRMCgAATCsADBJQkBKQQEw14BQRYHBMODAATDtgDD6QQBQRwHARDLgQcIBMEeAQEGAsEzAoEtAQEEAATEmgDEwYIABMk9AoEVAMTBlwDExMYAASoChMHDAATCLAKBFQgEwkYABMeqAUEHA9TCQAAACLAAxMJCAAEcCETDAQFBPQEBFMpExQgBARwHBMWDAATFtwEBHwgEw5UARMYzAQEAAYTFzwBBFAEBDARExUYABMVRAQTDQgAExoYABMaIAYExCQI5BAEYAEEMAsTEaQEExxwAQRgBwRQBRMdlAATH8wAExT8ABMgGAAESysTFVgFEyEoAATkBAR/ORMgpAAExAQTGcwEExsYABMbsBATGxgAExxMBRMjrBYTHAgABLgLEyQcBRMeCAATIoAABKcpEyAwABMhPAUTJFgADiQFDxQAATOAP1pMA/UAI0muvuCz872APk+7gn6iDAAxfxevDACxIHavuiU6sr42D4wkAHWgoo++k982DACxrlq3vcAv/j07urgwAGL1mV895R88ALUA7KO6UcuyvojSeDAAQRQrc7w0CuGij75YNpO9YVQAPnCsvDwAcW1hRT1Q47IMAPEI8BwqPAQovb7FRoq9sfn4PCGOsr7xJHdIAPEQFjyrvqag1byqLoA9qHifvkjphLy3vv48yIeQvohScWAA8oMNPJO+AEhrvPCrMTugoo++KNVyvFTaDDygoo++EGokvU812z0zZpi+SFEcvYLA5z2Ag7++iwCWvaaUPj3F9bm+4LPzvaAcBD2xgpa+8I+zvIA+T7vmE6++7HEQvRS+mz0WdpK+2I3vvHAl0z2goo++XgbfvIz2xj2goo++PoaVvO+/aT2goo++3naAvIgoqjyoAMEEEwGoAxMACAASCwsABSwDEwA8AwhIIQiIFQ94IQUSCDsABTMtEwBcCQj4CRIRFwAFT00TAAQECIwQEwEIBQSEIQgECgS/OASgFRMHcAAE9AkTE1QCBIgaEwS0BBMcGAATHIwDEwQIABMUGAAEpnATBGgEBBQFBMwhEwUgAQSACgREEBMHEAQTCIgABNQOBEgKCJ8+Ew7sABMR/AME7BsEkzgTFNgDEwoIAARUIQTICQjEFRMMpAEE1AkMwAQTD3wBExBMBAQ3LhMVuAQETnMEwAQPnz4FBLQQExZEBBMQvAAEtCkTHGABExAIABMS3AEIs0MEuAoELBYEUAoEsCkEZAUfFnQJGBNguAGxgIM/voiu871+JfFYAyIv7hgEcYCDP75GXYusAwQkAHHUx3g9QeOKMACmdh0FPqCij76YdQwE8QCJVre9eDH+PYCDP75I2iY8ADFEckgwADEi3ZUYALFQHLi97t1fPQzxhhgAMdi/C0gAcXY8k70MVAAMAPEA1EpzvMDWqroVsn2+yK+LDARxsBdMvoxKugwA8WmAgz++MfRTvUCxSTxM8Uu+quK5vYG8kz2+sWO+5Oq+vSH4zj3mgWC+iK7zvW7f0D2Agz++qCJtvWJjqzwPzXG+VEiRvJDsOz3LD4i+aenOvdsTCz47wX6+iK7zvWesAz6NsIC+UmDIvSvgAj6goo++Om4kvcAz2z14BPELIHO8qMcMPL1RU768PKK8wFLsO4b7X76co5ucALKL74S+3rugvOuwmDAAYZSAvBIoqlwBccaKlbxtuGkYAIi2H9+8cO/GPcwlCBgECDAEEg/nAyMAD/gHEwAIABIJCwABn2UIaAkISAQTEiQAExIADBMACAAIlA4PPAQBEwUcAwToGRMbVAQTGxgDEwEIAAhMIASACRMEGAUTAQgAEws8AAQkIRMBVAMTHxgABKASEwEsBxMdGAATHTQDEwEIAAhEKhMFzAkTCTgEBHgEBKwOEwt8ABMFuAgTDawABKwNBGAVCGAECKMyExJYAQQ8GgQULhMQ4AQEbzMTClABBAwUBNglBFAJExiAAAiedwS8AxMMCAAEhAQE8AgTDlwFExpkAQwsCQR0IBMULAQEeA4THBAABMQNExFoAQQrPQTkBAR/TAT8JgRQBBMUhAQTHjgJBKglExSAARMdWAUE+C0TGAAJEx8IABMe4AgPwAgVE1eEBPb/LFY4jr6EHWO+gI48PSw3jr6jsWC+dQjDPVY4jr6flGC+etDHPQZrpr4ZcF2+LLVtPRVYmr5Mh2G+BJnWPFY4jr66C16+YAL4uiw3jr6bd2C+xKHIPSw3jr5zjUe+vIwVPIovuL4QLRe+alUIPYyrqr5Wk1a+5B6TPZNirb6QKha+AJi6uT4orL4R3hW+gD5PuyDynb4mfTe+gD5Pu9XXjr7fI1u+gD5Pu1Y4jr6ql12+YCoWu1Y4jr5oAzq+ppz2PVY4jr6y+0u+eDX0PVY4jr6LA2C+f6fLPQ/yk75hiFm+XiDfPVY4jr4PgFy+gD5Pu1Y4jr5yVTi+gD5Pu4n0ur7WLxa+EH1JPZqsvL7gs/O992xFPb72ub7gs/O98isEPWrksr7gs/O9VCkqPHoZr77gs/O9IKmwukBK+Aki6ri8CWbgol89fX8EChKi8wMPmA0iBEgIBCQkBEgICPQDBBwAEwaQAxcDkAMTA4QDEwkcAA+sAwkTDAwCBBgIBOQtEw4YABMOGBIEC28TChAAEw7YAwRYCBMPdAAECCoTBhQHD1gkBRMJQAAMWCQTFBgABFwtBDAECDweExbsAAQsDRMIVAgTGBgAExgsBASoCBMQDAAEFAgTCdQFExYYAARoMQQUKghQGATMCBMZsAMTCwgAExxYCRMctAMTCwgAExMYABMTyAUEPCsEYAETE1wEBMM7ExaMAATYIxMP1AME0CQEmAgIKBIETBITGgQFBPApBOwIExgYABMYGAEPGAQVE3L0AfEIDYl/vmD/ZL4mjY49LTeOvhYcY772fjwMAPX8oBBevoBJ97p0eme+jHZhvpS1Jz2gDVm+VHU3vjBu1T19pI2+fqpgvo2syT0DNo6+jLJgvroOwz0tN46+A5VgvsLMxz0tN46+zZddvuD+FbsSGo6+kghevgAADLs8kVC+pJJXvoA+T7tcl0m+GAZYvoAkJzuAgz++rR5MvsAhPjyAgz++2uRBvl7xGD0mY0G+ykc0viojmj3PwH6+4LPzvR2tAz50bne+gTg2vuDcBT77cUi+4LPzvXPZlT2kBlm+4LPzvdqKvj3ogmC+4LPzvQvj0D0tN46+VwFgvm6pyz0tN46+kYBcvoA+T7t9pI2+csVdvoA+T7vHwEW+9ENVvoA+T7uAgz++nfNODACx984zvpWZlD2qzEeADXExCJQ9oPGGDADxDLG9Cz5UgIO+8KQyvmDQDT4tN46+xvtLvnw29FABMd1WOPAAdYCDP74hIzMMALHgs/O9sc94PWAEiEgA8QAS8Ak+cOiHvhYVK77a6QZIAHEW/zm+Ipn24Amx4LPzvfAj8Twm5IowAF+YGAU+2IQEMBMF2AMEVAgIhAQTFBgABMAGEwHIBhMjGAATI1gIBGAIExUYAATMAxMBsAMTAhASBOwDCJQdD9NFDRMM5AQEYAMENBIIpC4TBNgCBJwECPwiBEgXExEkAATkDASwLgiYDRMP/AQEa2ETBfQDEwcYABMHLAETCLAHCKgEBOAcCAApBGgyBMwIExW4BBMVOAETCggAEx8YABMfWAgEqAQEQAATFwABBFwNBPwIExgYCBMMCAATJCgABCAREwwgERMZGAATGbQEEw14CATDOwT8BAggIwTABBMcwAQTHPAFBCwLCM87CGQSBFQJExp8ABMPCAATJEgABLgoEw98HBMhGAATIZwJExAgBQREIwTIDRMZSAAEzAkEZBwTGwASBDQSEyKkAhMdGAAEpAITJCQBEx4MEhMlfAEXJSwSEyU0ABMinAATI/QADAIADnAFM4A/Y2AC9P8yAAAAAHKNL76t6oo+AAAAAEJTK76M/pQ+ADCdtjDdJL6QaqQ+yWLwvPLAIb5pFYk+ADCdtngfL76G3WQ+AAAAAEI+L77iO3U+AAAAAJ5GIL7APKg+AAAAAPskGb5WPK4+0OS8vCFNDr7Oxaw+pPPkvHSzF74fqaI+T1M5vQ5uP7363Z0+AP5DvVtCSb2H64M+aRjJvECTI741zWE+SQiDvCiMIb5Aoiw+WE6hu4CZJr5Aoiw+AAAAAPRqKb4y+DE+AAAAAE7cBr6qfK0+OFVWvAAAeDTAr6c+XHyWvAAAeDR4dqc+sHLWvAAAeDSMIKc+dB4fvWh5PL00Yqg+/WQEvQAAeDQempw+siIIvQAAeDQT85A+eoIMvQAAeDQ/mII+t4AvvZseVL2rhlc+xmrzvPqzq71Aoiw+AAAAAPzQKL4MAEHitvC9DADxCzCdtgAAeDTlbT8+DQ7qvAAAeDRCwVQ+fFyqDAC1QKIsPqAnEL3kSl4wAJJYwU68QKIsPrqPAQ+kCSIIHA4TGkgABHwCFwCsAhMAJAIIWA4IeBcM7AkTAkQEEwcUBQQoEhMCLAUP80odCCAFBAgFBCwFD+wJARMPqAIE7AQTB8AACBgiBDQiBMgMBDAXCLwJEwiwAASgEhMIxAQE6CIEFCcTClQPCPwEBCQFBBQXCEASBOwTExhoCQTsBAR3QA/MBAUIxCETHugEBCAWEw08BBMbGAAEcBYTDewJBAgFBLwEExDgAQT0BAQADgQcKBMeEA4THmgEDDtLDBAOExUwABMVDAETEQgAExLACRMd+AUEw0oI6DsEFAYTH7QFExvMAATwBARTRw6UBA8UAAEG3BZxgIM/vsxWi0wSYoCDP740z1gSdVYpKr4T7M4YAKIT7M69mhfTPKDAJBtxUMgdPC/oYjAbBCAJ9QjD51O9+JJJPIiEqrwAAIA02p0sPjr9G0gA8QDj0R6+cvbOvSDrIjuAgz8MAGJiemk9r1csHARIAPInERFtvZJuqzyaMhC9/ydevXKZLD7AxZG7TUi/vdqdLD7wRCK8x6NLvdqdLD4AAACyFMxOvHKZDABxAACANKDMzywJ8QBgHLi9otZfPQAAALKAFJvMAPEQAAAAsnL2zr3cqpk8AMQ1vHL2zr3q1rY9DE/ZvBPszmwAcciN87zXpqsMAARUADGY9mdIADEy/WZIAHGgKUe7E+zOkADEAAAAshPszr2+zRg+YAD4AaT7nT1AkbG6cvbOvR0psD3cFgicGwjcFhIZRwQBgogIsCAIcBIIxBIIlBIIcBIIlBIIJBcPkAQBCMQWBOQNBEQnBLAgEwhADQ+wCQUEf0kIXAkTGGAEBMADBPAmBGgKEwwADhMHjAMEaA4EfAgTB5QDEw8oAATUCQyoBAQYPATYJhMNkAQEWBIPeCYBExzQAARUCBMJwAMEsCwEpAQE6BYIqAQIiBITDewEEw10FgSAEwRgCRMXxAAIYAQE0BYEGDgTG+gICPAIBHgKBIgSExMUAgTkIQTcFhMYUAQIHDMEVEAEvBYEPA4TFowABJQAEx3cBBMb/AAE5AQMAgAOUAQzgD9F3AF1gIM/vunzTswMIlAh2AxxKDo6vnidSRgAYwAAALKf+3ADoQAAskm7Hr5UDoZMA3HQGCO+Ygu4DADyC/fWKL5ymSw+gIM/vr0PTr7A1sM6gIM/vp/7eAQxVikqDAC5gD5PuznHE77guCJgALG+zRg+IsIZvlTo7qADNTr9GzAAcQAAALJqxfDQA2KgKUe7n/u4A3WgXqG78ZkmeABxCc8zvgawlDwEcR7jQb4J6xgMAIToHUy+KEg+PJAAMWJ6aTAEIp/7MARxQBODvBqMIUgAE35BAQS3dBMAYAIPXDYFCLgDD9wDBRIERwAFrAMEjCQI0AMIeAgIPAQIDAQI3BoIy14IYAQEqAgI9AMTCnwNBFQlCHQNBJgSEwYcDRMDCAATBDQABCwgEwOsAwQkIBMNGAEE+A0TCDAABLADEwOkABMVGAATFSAMEwMIAASAFgRwFg/sNhkMCCATC1QABEwAExUwAxMPCAAErAMTFnADBOAVCNAHExRACQwCAA9AAwETP8wB8QS6vkS9N9NuPeLPe74g2Ni8jV9sDADxBBJw9bxC4lY9cUOJvnwudL1EkC0YAHFMbZy8BoJrDAD0ic70H7zKKl49rUaEvsiiBbz/qFk9MoGFvs785LwofFI9A2SKvqb3Q73iAeU86TSJvpXKiL1YCQU94s97vlBOWLtQHjc94s97vgAAAADZoDA9/wV/vgAAAAAi3TI9f/OAvgAAAABusTM974eBvgAAAACpcwG9YVSnvjQoOr2OGuA8hVaKvirHmL2pcwG94s97vgAAAABIKCw9DADIqXMBvSmfgr5kS+m7JACT4zvXPOLPe75yKQEP0CIJEwkkAATLShMAZAEI4AIIyAII4AIIWAMIQAME4AIETAMEdBUEnBAEoAYPoAsdDyAZARMFDAMTDOwLBKQdBBAABKALFwYEBxMGOBQTB/gGBJQCEwekAgRwCwRAHQTMHghoGQR8CwTnYBMLuAIIlCIEw1ATEnAAEwsIAAiYMxMMFAAEAAwExBUEZB0E3AsO5AIPFAABM4A/S/gC8QRS15O9amWWPQP3KL7Ws169ZTFwDADxCAAAAAD2Cyg9m8l4vgAAAAAmCyo9Lj16DADxAKwrLD2ryXu+WXCcvFSMawwA8jdS15O9APmcPeQbM7673pO9SOx1PbNLNr5S15O9wm7QvAP3KL4vBG69uo7rPAP3KL6QRbm7DkpFPIvJdb4AAAAA5cIAPdpqYAD1ALgn1zyryXu+scNEvQPkbmAAcRBxhz0+fF1gAHEEtOW8Dk14YADyWqzk9ryryXu+kBmKvSCGAb0D9yi+Kp9wvZdRwjwD9yi+RHHpuyCGAb2ryXu+AAAAAG1K7zxQAHu+XsiIvRAPBT2ryXu+UteTvdpnPD0cVWy+UteTvdJaCj1fV3W+lDjhvCCGAb1+02C+ivcCDygDCgjgAghcCg8gBgUTCFQAEwgYAhMACAAILAYIfAMENAMEWAITAfgICHgcBEADBCAXEwLABQT+wQSAGAiMSgRzWQh8EwS4NhMQXBMTBAgACBgrBFgDBP9oCDQDCEwDD5tfGQTwIRMS3AATCpwNBENaFxIQAARcChMM5AATE8ADExUkAxMOtAAEr1kE/BcEUAYTF8wDExfQBATEPA/YCQEE8BwTESAAExOsAQT4QhMVPA4PnCAZEzOIA/EEZ4zqvZaUpT3w9Ci+SuiivSraogwA8Qgh5pO9Tm+HPXt7Xb4h5pO92288PbhUbAwA9QBHVgo9NFd1vqKcDL6kgUowADVtXJYMAHGm95w9JRwzMACxUt/2vNDNe74mzpgoA/EE0M17vszwD74ghgG9nBA4voAVEQwAcQaoNb663hMMAMQOsC++jKgPvpqxSjyQALGuc9C88PQovizF3EgAcfD0KL7gcwwwAFLw9Ci+WscCDygDIhMNPAATDZABBMAECPwREg4XAAGULghYAwQcAxMGsAUEPA0EEAMELBYEUAYTDgwAEw6oDATwEQRsDRME5AgEiBsE+C0EfAMEaAYEBAMTCiARCFwGCJQfBCAGBJgWBFAGBBwbCDQbCMwoEwugCQQAAxMMHAEIJAEIAgAOBAYzgD+BaAJyAAAAAPG1Fzgx8gPAfLciQ3k9fgjyvU5Erb0iQ3kYAHEAAABuEzI8wDDhAAAAIkN5PTGwEb6KUs0kALFgSFC7hnrIveqRyiQAhGBAVbsy6KY7MADxCMZljTsgNhe8AAAAAGIlMT1E6Bu+MZ1pPADxCLjuKL4SlB2+IkN5PbaXzLzJ/oy9UD4ASADxABKUHb7GOTY9kDvovBKUHVACtUvcT71QJt27gMeXYABxkEZcu0SYmWAAokSQoLvrrRi+Jyj8BfEIuO4ovvulcL26Q8I8uO4ovogObr20kesMAPEMBsFevRw3cD247ii+gi/wvUTBYT3f8ii+DiAEkAD0AbjuKL4FmB2+wBS8vLQ3eL2oAMRzcBC+LqVYvdAzvrqoALEghgG9OKAaviCBtQQDMfVHCxwH8RB+q7i8mqC1veLIDr1EBlm8fvQKvQAAAABQuvK7xArjtABxQP3Su9hk0QwAoipmGbwFXxi+knRAA/EIuO4ovroxAb4MJra83/Iovg+cDL7YgUq0ACI5iDgBMTaFEEQBYrTteD0PgQwAcUTlWj14whUYAHFHGk09XhEWDADxAIKnaDwsWBm++6kPvg2ySggBEvYHAg2gAwhMAwisEAhsFQiIAwjoDBMDVAAEFB8TAPACBIwCExAkExMACAASHwsAIwAf9A4TAAgAEiELACMAIVwFBBAHCAQHCGQHBPQDBIwDBBAHExfgABMXOBgTAQgAExkYABMZrAMTAQgAEwUYABMFFAQEp3MEVA0TB9AABDwoBJQfBPwMEwZIAAQIBxcNoAQTDnANBDgKExCgBAQoChMJ7AAEiCME4AYE/CwTFAwAExTMBgSoNxMKIAcEJA0E1BoTF4wAExgMBwT3WgS4FQTYERMNyAYTDqwAExiIEBMOCAATIhgAEyKUABMOCAATHBgAExy0ARMOCAATHhgABBwjEw7gARMaZAcTGrgEBCQREyD4ABMhWAATEmwAEyMQABMj6AcTEhACBFtbBMw3ExM4GgSYGhMjIAETFRgAExYEAAS0LBMWdBoEgEMTJBQCExgQAhMmEAEXJmBDEyegNxMYCAATKSQAEykkARMZRAATJtQREx/gAhMbJAATKigAEyrcABMdFAEEyC4TKqwAEyMMABMkpAATKkAAEyQIABMoGAAEo2EEi2YTJYAABPw6BHADCAIADhQAM4A/acwC8QQAgHy3V3EQPkBIULtOboK8GAMdDACEAIB8t4de8D0MAPUAC4QPPqxKAL2vLJa9k4YYJAD1DGRM8z1qXLq9QoTqvRyapT237ii+3EetvR9DeTwAcR9DeT39BPJQBXEmEdo9ZBOGDADxEKqLxj0Qzv+8EpQdvo/evT26pMS8VEwcvnL1uj2AyLoYAPEApQqyPQ6csrz7CNG9/OmzVACiW1cJvkHSsz2mp/wE8Qx+vLo95lfsvQCAfLesaeU9nCzZvSp4zL2ceKSQAHEoMPq9FAGQDADyD0aEHb4fQ3k9b4YQvgCAfLccjdw9JszsvUpVzb2dTLQAIhKUJABE9q/MvMAAMTStERwG8QR+Trc9ulGJvQWYHb5H1Zw9k+olzABxkuaWPRrktrQA8QAfQ3k9rXEQvofaor2226J4AHG+HAS+nUx5DAAxxJ8LhAAxELMhhACxuIWgPcx5B74gp2k4AXW37ii+zKXnDAAixgABAASDcARYMggICQgETwiYBQjIEghsDAhoLRIgUwAjACBAAxMACAAIxA8IzAwI7AUEgAUTAyQABMQPEwZQBQQHYBMCmAATCHgCDEQJEwsYABMLLAUEkAwIbAwEICUTBlAEEwQIAAioDBMJiAAEBCUTBkwEEx34DxMdTAQTBggAEyIYABMilAMTBggACJgSExQkABMUAAcEX4gTFRgAExVkABMHcAQTF+wAExckBRMHCAATFBgABOw2EwcMBBMiGAATIpQAEwcIABMYGAATGHwGBHwRExkQBgQ0JRMKwAQTGhAGBPA+EwuUBAxIEBMNqAATDiAGBEQdEw2sBBMW6AAESBMTEAwAExzABRMccAATEigCBLQtBEwpExREARMfIAATICAGExZgAASABQT0GwQIFxMcXAUTITAABHwbEyBwAAREQwQ8BQSsTwwCAA/wBAETWmAC8kcEmB2+lgiyPZqGsrx6Dyy+/h/CPYA+T7sEmB2+8umWPaLJtrwEmB2+WNq9PaJ+xLzKqC6+OKShPYA+T7u6QSm+qMJBPbRjTrxzgSW+qMJBPTbgg7w7ZwwA9QieroS8BJgdvv6Bxj0ms/+8O80/vkoI6WAA8QCowkE9vHrjvBh5M757GEsYAHH9LDW+qMJBDADxBOl+LL64iug9kuw4vebYTL6Wuf4YAMQEmB2+1RvWPQ7eb71IAHVeVBa++DCQPADyDwSYHb5RBNo9+hmGvX55Tb5FxOI9WpB4veisfb7cQkhUMesQHzAA8QjcsxS+BJgdviHzWj2exBW+4K+OvuTtqmwAMSTfcSQAMXa4YGwAcUm0uj1nW+wMAPgdEft4PUGDEL5ERCK+fHFfPZJ/EL4ioGq+QKCSPSzud73faiS+qMJBPULFDr5kGwiEBAgMFASoARMQkAITAAgACHAKCIgbCBQRCIgKCNgED5wEARMEFAQPnAQBEweoBBMHqAATAfQNEwgYABMIbAMERBgI3FsTFCQABChGEwEAEBMRGAATEcwEEwEIABMLGAAE7AQEFAUTCpwCEwuoAA9ADgETERwABHwQEwUsAxMdGAATHYgEEwUIABMQGAAExC0TBRwEEwcYAAQMDxMIBAQEBA8TDvAABJQyBLAtEw/kBARgGwRoEQSAERMNJAQTDiQEBJQKExEUARMYQAATGTQABEgbExoQAASEBAS4WxMcGAATHEAAExMIABMU4AAENBsTFVQEExY8AghUBARQBBMYDAATGzQBBGgbBIACCAIADhQAM4A/QqABIgSY+A0x0KAaQANxdoVoPMRWGQwAsSCGAb0M6U+9rxltuA4xfkWwNANx+xY0PYigFiQAscE1Nj1ML+i8aoEqJABx9WsAvYK3mgwAMSCULzwEYqjCQT3dUDAAoqjCQT2uj+O8Q2ZgBPEEYriEvCS9Jb5+Az09GJaCvB7fRTwAAsAEFZ0MACZGLhgEIvTd0APxBMzNYL2EaSS+jrpBPRvCDr5kayHoA2KtFxK+IRMYBPMCW7MUvkhVKb5sv0A9GHRNvInwBGaYo068PiqoBBN4MQETARgBBJAICIgDCLANCDwICAwED3AOBQgEEgjMCA/cAwETA4QAD7ANBRMDmAAEBAQEeAgEEAMEdAMMyA0EFB8EyA0PwBQBCMgND6wjBRMIgAATEuwMBOgVEw8YAAw8GBMVGAATFVADEwgIABMKGAATCqADEwogAwQUEgQAGAQXfhMMdAQTEzADEwwIABMOGAAE/AcE82ME+BQEYAMOCAMPFAABBkAbcXbLsr4P13jwHXH7OrK+2xWMDABx3I2yvm4idwwA8gsQtbK+mqd4vXDTYbv42q2+sCf+vcAFVLvP4gwAk4A+T7vGlp2+H9QCIg2QDABxwAVUuyq5mhgA8QQ4gy+8ol6mvpObb722SQG9TkaiSABinEPvvMgSDACxgD5Pu3AZhr7LxyB4ADFwGYY8AHFk6EW9V2SPDADxBFp/Br0xkJS+xbduvcH0hr2+dpBIAHHNIIK9cBmGDAAx3npwDACx8PR9vf33r733CIk8ADH/ITkYAIiwJ/69GiSgvUAbCOwCCFAiCFARCPgCCBADD+ACAQS4AgSYBgScFBMGHAoERAYTCMAGBLAGDyAiAQSMJgQEAwQ0EQhACwjkOAhEIgS0BgQwAxMGSAII8BAINAsTDiQABFgGEwbAAhMHCAAEaAYP/BQBBOQCBCAVBDQbBNQCExEUAwT0FxMSjAATEswGCKQGEw4oAwQgSASsFwTQBgRQHhMSVAAP+AIVBBQGMSZnOiwC8QBoYyO+0M4yvvIi/r20eCkMALGwJ/69eRwUvqpmeiQA8QzqQ9O9i2aBvqRzaL03Ndi90M4yvto0db3oyTMwAHGYG9O9IlwtDABx+Ln7vS5jKgwAMeALrMgCE2+YAkTfhHC9DADxAC4uoL13yIK+8uZtvSpJzRgAsR+GAb2CAUa9mBdtsAIxK1uwbAD1AB+GAb3K4Ai+0M4yvrJZcVQABCgDE2/sAnHW+a+9D+JFPAABpF4DPAAxK984SACx4DsHvTnaIb1sODYkAEiJvA29FAYI1AIICAYI/AkI7AII0BMIQAMIKAMICAYEdA4ExAgEKC8IxBMTDmwJBAACEwEIAgi0CRMPJAAEjAUPHC8FEwM8CQRAAwToFwRIJQRQGwREHhMEiAIEGBgERAYEVAkTEgQDBHdpEwh4AhMJ3AUTENACEwkIABMRGAATEYgAD0+NAQQcAwQQHgSMJRMVRAATFQABEwwIAA8IBgEE/AUTDywGBIgUBIwGDxwDFRM5lAciyOTYBWJwv0+7MhScBWJwv0+7UNwYAPEE0MhUuxYnrL793hW+cL9Pu5emgygDse44gr2XpoO+qQNEGAAiA0c8APEIMFbvvJcMob6xOhO+YIvpvHvwnb7FfTckAPEIiKWDvsMlWL66Vs28l6aDvm4s/r0OQqdIADFlHVwkADFQdpAYAHHIJIK9p7qTDAAxcYFqJADxAAgqPb7jRj69baaNvijGXTAAcULWjr6bJlsMALE7io++rCgOvsEOgTAAkiesCb4moaS9Zv8IDQwJCLwCEwIkAAyUZAgwCQRcARMQfA8TAAgACEQGCBwDBAQDEwVsARMCcAUTA8AMBGgFEwMYABMHKAAM/AUEoBETBWQCBHwMEwk4AAQ0JBMGPAII8AUIGCETCRAABNAFD+wWBQRkKARgCRMM2AITBwgABBgGBAgkEwkUAAgcFwT4FhMSlAAE7AITESwABFAyBFQBCAIADhQABkQn9TSJpYO+LB5cvmA+T7uJpYO+fyk9voRUPr16pIO+piVYvv5Mzbwo/1a+ULxMvubRob2wzjK+1hVPvqGASr0pklC+xJJXPAA1wwJESADzBq6tCb7FpqS9Ki15vncYCb4Fk9K9sCAG8QAYfCm+sM4yvv6eP76v9u8YAPEAsSVOvhOsKr0aw0W+6ERVSABxWRZKvrcyVgwAcbDOMr753igMACKJpTQD8wJUSIK9iaWDvrkwBr4QkKW9gHQGcVJK070yZjpYAzHfYSNsAHGwJ/69ERoUDAAx0hZCSAAxbFx9JAAx0HPISACIAzH+vaZJp71EJw/IAgUPwAUFCMgLCAAJCCgkCMQUCDQDCOAPExbBAQhYHwR8CxMAeAIEEAME+AIPzAUBBBwDEwjsAhMDCAAEVCcEiA8P2AURBDwJCBQeCDwhBKwUEw5YCBMECAAEaAwE3AgMRCsEmD0EKAwILAYEIAYTEiwDEwkIABMVyAAEmCcEhAMEGDkTFCgDBAwHBAwJBKQPBIARExFQABMWAAYOLAMPFAABBmgz8RAkxAC+FoQCvcwXM76I1bK9Aqw/vUMaM77xRum9RjMFDABx1HHsvUpGAwwAcVt9770ghgEMADEuRBLADrFDGjO+4JMXvpo0ExgAcVfKMr7mUHMMAIRgyCC+smQFvmAA8QRKZjK+Qxozvg7Rsr1P1XS9zu9teABxIIYBvXC8bhgAk85IGr5kgTi+x9wg8gucpzW+6oMpvrMNaL0TnEO+V8oyvvEudb0+zmwAMWI4hGwAcdjFK76CbtsMAHHMZim+WLL4DABxaa4NvsxbI3gAcXElCr489CcMAHFlrf+9PFE1DABi1Kr8vWBrDACxiNWyvT3QKr5IU16QAHEw3RW+ddFTqABxOOBgvYK9ihgAk2L2vb2+BHe+VpAh8iODDTi+JX4kvuUXY70FBEu+x4Yhvh5v+L21M0G+XmgcvmK0971Tj0i+wXz+vbRYNb6A32wAj59j5L0cLoa+aDMpCIgDCHgJCLAGCNgJBHwDBBgJEwGAHAQkQRMJgAIECBMTCqwMEwusBhMDMAAEYAkTC6QREwQIAAgEGAxUCRMF9AUTBrAGEw4QBA+wDw0EmA8ELAYXCPAIDyxVAQiYDxMWwAkTFtwABMAJBKgJBCQ9Ewm0EhMYKAAEgB0EsBcEvA8TDJgSBGQ4CMgXBKgeFxkMARMb0BITDQgAEw4EAQQ8CA8IZwEE6AwTHeQDExFkFxMS+AAExBcTExgABFQdBOBJBNQXExUcBBMf6AAXFewXExYYABMX+AATINgAExcYABMeGAATHmwaExgIAARMPRMc5AATGRQABPgXBFAzBH+JExz4AATsMw+oBBUTbwQJ9E0ayLK9q2cyvjQcM76VzLK96FL9vWYCZ74ayLK9pdAqvgRRXr4AQA+3JjsUvkDlob6K6XW9Mx4wvjQcM75uhYe8ehEKvswXM77KwVi9QsELvswXM74ayLK9Oaw/vVQAcXxr3L1Il3RUAPEQmi34vbUrgr4gnzO85+XOvUpbr74AQA+3/EP7vYdYqwwA8QCeJh6+qIiBvvIwhrwwQQucAHFGu6q89lTYUAWxAEAPtwYcB75B6kswAHHecaK9GtRWDADxDOq5mr3Pnle+y3jMvEGHnr00HDO+kMU9vf7upzwAceZ4dr0ghgEYACIayCAFMdLFbpwAcSXkYL0KvIoMAPEQTmXkvUMshr56HIq80vhXvaRCsL4sewK8K8HNvSqUsGwA8QCI3PO9cKesvsB4N73iZVNUALEAQA+3qh6PvX59XSQAdSCGAb18oIIMADFcUacMAHFWNga9v06oDADxBOg2Cr3/86i+rNxfvGB1Wb1QebEYAHG5xe29P7StDABicDEXvQEHIAGPYNuEvZT7q758T0ETAcALBEQREwFEBAQQABMIwAMTAggABMAEBPAEEwLABARgCAR4GxMDyAITIugEEyLEHxMDCAATIxgAEyMIAxMDCAATHxgABCxGEwNkAxMdGAAEACETAwgDExEYAATIahMDUA4IKGwTDCQABKwOCKQOCGwdBFAFExMMAATUEQQkRwSkOBMPZAAEWHATETAABFAFEwVYBAQIEhMTVAETBwwAExQQABMUUAQTBwgABJgFBJwIEwhoBBMXdAUTF4QBBFwFBAwMBMQhBFwFCEQFBGgFExeQBAR6wASYDxMSeAQE+CITFFAFExSsABMRaAEELAUTHCQFBOxQExvcCQRYGAScPxMeGAAEmFQILAUTFRQFExj4ABMY6AATFqQABKwAEx8UAgQsBRMhIAATIRwFExksHhMiEAATInQCEyBYAgRwTwQEIxMhfAITIsABDAIADkwFM4A/nyQC8pP/QSe+wNlPvnbzI70TxgS+Lv0mvhgbE7xYyjK+uBdCvoA+T7u6qCu+Kp1OvmTOEr1YyjK+SBhPvneCSr3Wqvy9TWY1vmYTM74Q0bK9SNI3vsAbFL4Q0bK94803vl4DD76eYQ6+6w+wvVBgQby/FhO+1L6xvbjIBLw/qgm+33QmvhCurrsQ0bK93oYYvoEWor14xRO+troivoA+T7tYyjK+sF/UEvUMWMoyvgwiTr7jsiq9WMoyvoqeP76Y7e+9PTH9hACipDO6vfhtG77OF5AAJgMsDACx0WQyvmYTM76QfCqUCvEACWwAvRDRsr1k+qq9DszADACxpnIMve5LCr5ukLVcBfEEHUcLvu+qHb75uba9gD5Pu56zLzwAMZjj5CABcfI5B70I0SGQAPEAexgdvkxwEr5qrg2+Z10jbABxciUKvmrzJwwAYmet/73rSywBcY4J/L1bhhSoAISCAvm9eswBvbQARG6zP71QAbEghgG9CSMNvljKMngAMaLzOGwA8QCCtPu9BGIqvs1mKb5st/gwAHHYxSu+23LbSABxgAQQvvv9cQwAcVjKMr5Vb3MkANPhkxe+tBwTvWYTM74vnAtTZhMzvl20C7FmEzO+80bpvbYYBSQA8QwQ0bK94j0MvYZEHL4Q0bK9xGwJveSdGb5GVLggATUmJBWcADGV4ggMAHF7K9O9YFwtDAAxqDqESAAx4MbJMAAxpqQeSACfAI4LvUqqG74ypGA0CNAKCPgFEwkEBgQgERMBbBMExAoTB0gEEwEIAAQcBgQgERMC5AoTGNwKExgEFBMCCAATGhgAExqYAxMCCAATMBgAEzBgJhMCCAATMhgAEzIoaRMCCAATJBgAEyS0BBMCCAATDxgABEw+EwK0AxMOGAATDgAGEwPcBARsCwTIBRMEEAQEYAsTECgKCOBVBNQFDBwGEwYoBRMShAsTEpQEEwYIABMtGABTLQAAADQMAFM0AAAALgwAEy6QBBMGCAATFhgABIgOEwYkBQQ8DxMLPAYEHBsEaDoEyDYTCKQBD7QLBQhMBgRcKQQMKRMJYAUIWAYTDMQBBBxMBKxDExqkEwSQCxMPKAYTHRgABDwLEw/ABxMQZAETHlwBExEYABMfEAATH9BfExEIABMnGAATJwQGExEIAASIBhMgYAEEgCATInAGEyJIaxMUCAATMxgAUzMAAAArDAAE8F8TFHgoEzAYABMwmAITFAgAExmYBgTXjxMZGAAEsB8TJPQAUxwAAAAluAATHAgABKgIBGgpEx0YABMe+AATJgQHEyBwKRMo4AATKPQoEyAIABMqGAATKsAAEyAIABMsGAATLAgBEyEMABMtSAITLgABEyQ8AxMm/AYXJqwABKhwEyZsAxMopAAEaCkTKBQBEymMABMwMAETK1ABEzSMABM0fAATLOQCEy3gAhM0hAATLxgAEzMEAgwCAA94BwEEtCTyA+yQrb1gAzi+secRvgAAAAAaGEA/YhvIsr360TwHBAwAscAbFL4byLK9FmcyTAZxv+Z1ve4dMAwAsQAAAABUXYW9EARLfC7xAIsqZ72APk+74AMMu1othAwAYhvIsr1khGAHcWcihrxzPws8APEIlsyyvWyoDL6X9N69lsyyvZZ/Dr7j8OcMAHG6cxG+s132DABxuCYMveYyHIQAE4pUB3HViiG9q7gexAZx63aHvHgPClQAsQJszLyiiZ69ZhMzMAAExAZTG8iyvbZgB2IbyLK9MfJ4BzEWf3YcBgSQAHF50kG9PPD+eADijjPgvURC470byLK9HkWIBmIbyLK9hL4kB7GWzLK9hssLvc7oGWwAIpJroAZxaZOTvb3ESAAHE6iVARMBNAUTAAgAD6waEQRMBhMGnAQIRAwEjBQIZAYEWAYEiCAEcAYEZE4EKt8EXAwTDIwABIwEBFgGBHQMEw3wBQRcSQQIBg/gBQEE/AsEaE4EJCQTBvQGExGABQTMCwREKQTwFwT0IxMHNAQTFfQABHAFEwekBBMWGAATFiAGBKRJBMgUBDA1BMwLCCgRBLQLBIgGEwuYBQTcLgRXoAQsEhMO9AUE2CAIBE4TDsQEExn8BgRgEBMOyAQEhCETG6gAEw4IABMcMAATHEAABDBACOAFBNQFBJwuBIAbBDwBEx08ABMTqAcEB58TFzwBBBBhExwQABMX7AYTFmQMExpAAAQkEQ4oBA8UAAEGc5TyExHcnj0A6py8aSMzvu7FgT033oU9aSMzvj7ctz0Kj6097B4MAETwsXW8DADxAADqnLylRR2+xpDGPADqnBgAcbnxkjxoS3kMAHGpoSE9lcmsSAB1i+OtPeLitEgA8QR+6qw9ZDsnvnXltz3+1BI9Q08YDABxUK/muyFnMHgAsbh3VDwAgI23Sr3uYADyFwCAjbcAYBM3AOqcvOlC1b0AYBM34GQZvLtcGL4AYBM3gMCgu4itDADxABo8MT3+6xu+fImDPIzjFHgAcYWLhDxH+xUMAPYDAGATN3uL3D0b1Oy9EkumPVY+nAD9RCuZqz2t5A6+2sQFPZp7/j1Gea69Pty3PSovqj3q8+m9deW3PQtkBz0f1pa9Pty3PSWsIz0AgI23ML2qPWYLgzwAAIg0AXsOPcCFEroAAIg0dLwTwAAxVq2ZwADxBD5E8z3UU7q9ZMWDPW6yzT1QBYUYAHH5hA8+MjcADAD0AUCMED4AgI23+lDdPIdq9j0IATFYUmogAfEIAGATN8iajTvwNxe8AGATN6CwW7v8mpkMAHEQJdO76m/RDABxAIPyu+b44gwAknjCibx0Y4a98L8EAZgcEwIMAAyAHBMEGAAEEAQEH5QSHQsABcAIEwCwBwisGQiMHA8wFgUEFAUTB7wED6wiDQ9YEREEuAoTC3ALD7wQAQgMFhMPzAQECAUTBjADD+QEDQQMFgSwEBMRzAQTEagDD/wEBRMIsAMTCbAQBOQEBDBTBDQWBMhEEwowABMYDAAMyBAIDFME5B8EwAQTDMAEExsMAQRMSRMNDAATHLgKBLAQEw7IARMp2AQESG0TDugIEycYABMnBAkTDggAEyUYAASYTRMOSAkTIhgABLguEw6ICRMfGAATHywBBAQbExEYABMRhAEELCoEhCYTEzgGExQYChMXQAAIFAUTF/QJExYIAARwUxMffAATFwgABLAKFyIoABMgMAETGAgABEgBEyMwARMaLAAEEAAE15oP0E4BBPgKEyQoAwR3mhMmEAAERDQXHdwKEx1oARMpJAATKZABEx1QAQRnlRMiZAsSEHsDCQIADhQAM4A/TvwHMdy91ewFhOweM75anCs+vAUidOXUBaK0QR2+dOW3PbiH7AVx2OA3PviZcNQFMdjgNzAAcfXcxr1G6gcMAMQAkA64dOW3PfxeVDwMACIahzQGcdjgNz6Rsmh0BfkMdOU3Ph07uj3bHrO9dOU3PpBYYbxOVWm9J/EaSABEDLIjPUgA8QDsnqs9luUOvoFABD6SbtMYAPEVXMQxPi1VAT4AkA64PMg0PgA+Aj4Atce62OA3PmEzAT4AFR27qABhgLg9wf29bADxAK5B6j2g0CO7dOU3PhDa20gAhNjgNz5glkC7bADxAGw2qj0N7um9c9E0Pn02AmAABVQAQ5AOuJBiAQQgLgTURQi0HgjkBA9QBQUPIBsFCGgFBBQFBNgnBLghBCQFBCAhBOAJExc8BQRXmBMCRAMEgBAErEUImDgEnB4TCxgCBLQnBNwhBNAAEwx8BBMGCAATFRgAExVMFBMGCAATGBgAExi4AxMGCAAIXAUTDSQABHxcEwioABMPCAUEgAUILBsP5B4BExMwAAwAZgSQDwSoJxMKHAQTFTgFExUAChMKvAkTEhAABEgWEws0BARACxcPVAETFxAAExBkChMReA8EjAUTEQgBBHgPExl8AAQQEBMVEAEMAgAPrAMBE12UAfGNSvylPcDGN74XVY29Pdy3PVqcNL7AR4y9712ZPSCUNL4AgI23nOw2PUgIJ74AgI23WFBaPOr8GL4AgI23WeWuPAOwG76kYJy9IB9UPSOIHr7sHjO+Pdy3PbREMb78SCa+dOW3PaoZM74wJuO9Pdy3PZUhL74AgI23Pdy3PVs5Fr4AAIg09p2bPbc4G74AAIg0dxl+PZTXFL4AAIg0MFMxm6K9kAg0AAAAmAl1SEIZPaP1F2wAMbPaLwwAolGiXj0yWze9aSNsBHHW0wa9eg0vbASmjqUmvgBRrb3WsOwJIj3ckARnpUUdvkybRAlhAAAAsOZaeAAmUYN8CqIUe8I80XuYvewexA4EaAkxDOCe8AQiaSP8ADE4QwskAHEB4HM9jE7P9Apxyyt1PSxozgwAD0COTQTcAxMJtAMI+A0PPBoZD+QICQSsCQSoExMNaAMEuBkTD4gZBJwDEwacAhMHoAMEbAcTBuQCBEgjExB4AwSgAxMSEAAECAkEFB8EvA0TE3gDBIgDEwwQABMMeAMIiAMTCtgHCKwDExQsABcUmAMEOB8TDJwDEw3ACBMXsAcIvE0TDqwDExkAARMZxAME1A0TFhgAExasAwSECBMVGAATFfQHEw4IABMYQAAXGRgBBIxpExAkABMcTAETHNAAExHIBxMeNAATHigABDAEExgYABMYKAATEjwABEQfBPAeExbgAAT0GRMbGAgTGAgAEx14AAwCABwQEQAHYARicuW3PbyfVATyA/utEj5MWSG+37iFvanutz2gHwwEYqnutz3WPAwE8QRy5bc9sHPbvEhtI75y5bc9jx0R3ANiqe63PTDV6ANTqe63PVhgBHG9NxU+t4ocJADxBCSfKT73K5y9Uo+OvVfqIz7TYpTEA3Ee5hg+ksHjDABxqrgMPi6pHdgE9BZz5Tc+wLr7vOweM754veA98QQPvgAAiDSiChE+qX6SvQAAiDRFhAgDqAAElA5iqe63PfBK6APxBOxB0z2w+Cu+aSMzvvJOuj1eXjCQAHF6FAU+FKIEGABxRBQ1PqwWApwEInPl5Aix8eHGvajwHD4EIP5gABdZLAnUc+U3PtBO9ryF+y6+JsAIR4CNt9pcCTXe4OZ4BNNz5Tc+nIXGvCokCr6ukAETAQAED0ASGQhgCAikGAhUCAhgBBMK3A0TCnADBJgYEwwYAAQwEgSEBBMNGAAEJBcEsBgTDqwADCAYEw9cEgS4BwRUHghsHgSoBBMSdAQTBPACBBAABDwEEwUMBBMGhAQTE5QDEwYIABMHXA0TFCgABHQNEwiEBBMTFBETCAgAExYYABMWIAQEQBIEODAErHITCkgECFwNBDhzEw84AQRoKgRcDQQMEgjkFwR4BAjEVhMXfAATFhwIEw+QBBMbSAQTG7QDBDwEExcQABMXMAATEAgAEx0YABMdHAQTEAgABIQIBGwEBDwEBGgSEx0sAQSwIwRkEwQ0GQRAEhMZBAETG6AAExdUBBMZgAATHnwEDkwEDxQAAQaUFvEMsciDPYzjK729rrK+GACNPQLF0rwyIbO+BDKjGADyC6//sb4AcBM3jOMrvWA0q74AcBM3FiYXvX0HDADxBMelMz1YiYG+2OC3PfhFlrwee7IMAGaM4yu9/Io8ADHKf3pICHGJEWU9LQeBSADyA8zPMj059YC+taUhPbrIrD3lJ3gIdULjVDxapDtIADE9PlEwALFj/yc949B4vqCFBJwA8QjlJzO+afWSPPgjebzlJzO+yIyDPCXTFEgAYj/lJT04/lQAcebnrT1g6LQYALF05bc90jGuPU62O1QA8QC3kDA91QV/vteOhDyg3hUkAPEEvhNKPR5Hgz1oIzO+PE+mPYM6tAwAcdjgtz1Wka0kAPUA2OC3PdM8C73lJzO+trFhkADyA/Qpgj0mf428aCMzvsbPqD2ydjwAEqhHBA3IEQgkBAhoKxMbMAAEiAITAJACCEgECNAWBFQEBEg3BMguCEwxCMw/BExJBOgWEwOMAwRABARwSxMDrAMTCkgEBDBFFwMsBAR0LgSwUgTMBASoDAQcABMJIAQTBwwACDwuBPwbBKgEBMAIExGYAAR0EARQFwhILhMTUAAEkAQE+GgEzAgEVAwEPAwTFzQEBKgHBJQWCGwMCIgWFxbkCAgkWxMaGAATGkQEBGAEExtAABMRFAkTDxQAExzEAQSACAQkBAhUBAQwBBMXPAATEvADDzAEARMZeAUEPAQEJAQEKBITF7AIBAANEx0kBBMaGAATHBAABMAIDzwEFRNpJAYxdOW3+AIx6Yqx3APxBLY/lryKe7K+MGoWPozjK70W/q4YAPEQjOMrvQc8Ub4J/Og99CwivO27sb4VtiA+sFjzvAAHryQA8zJY64g9DKNnvqvutz2OH2U9tweBvrRc4D35yzc9ko6Qvgt+5T0zATA95zWSvijYIj6M4yu9uHGuvrkwDD6M4yu93NwD9VxTMQu93Cczvv3BFT6Ye0c9QhiPvi40LT5W8gA95pmHvtjgNz7/4gU9XjZzvnTltz3jGK49AtU6vqvutz32Mq490LM7vlfnEz61u089Gl+NvrOZIz6M4yu9cuCrvtjgNz6vHxW9WdNavipuIngAcfTHyD24qEf0A6J05bc9/Y+tPdwnXBE1PL1oDABxEXhJPWD5R4QAccBNDD1Rp3AMAPEETP4IPfv5cb505Tc+8MiPO4zfSxgA8QTpbRW9VqhXvgPxJD6M4yu9eRVOGADxDM6Y+7zcJzO+0fQLPoROzTtoIzO+w335PXh9qwwAcRXgCz7g79kMABLGOwQNeAQIxDUTEyQAExNUBhMACAASFQsAAdfGEwsMABMLCAQTAAgACFwREhcXACMAFwwHEwAIABIGCwAFgAQPnAQBBEgbEwYgBBMBCAATCLwAEwjkAwTAPxME8AgEeBsEfCwTDJwCEwmUAw9oDRkTCqQABKwaEwYICQTYCAQMGhMHOAwE2AgEsDgTCHQABHwiEw8MCQRcDRMTeAQPzBABBMQRBJAIBPgDBNAgExlcAATsFBMNvAMTDmwEExpkBAQIDQQcMBMb4AME1CATFJQBExfcABMRsAEI5AwE8AkEACcEYAQECCcEYAQECCcTHSQCBBRJBBQnBIhGEyDMBBMWmBUTIhAABHAWExb0HxMXjAAEgGQTFyQAExgEABMfzAATGAgAExkYAAwcFhMfFAkE4AQTGjAABAwBBKxMExCYAggCAA4UAAfAHwMMBFQM4qu+G4QEUnOuvqa1DADyG+4hhr7mcio+iAuwve4hhr4A4Ss+AFW3vR6kqb7MJys+o7y3vY4zrL7gZCAFhEv/rr747Vs8PABxWlYgPl7g+TwA8iP2Qhg+4kkavu4hhr6O3ho+BAYZvmUBqL4wdxo+HhMYvqaYqr7x99g92Ecovrr7q74u1sgJMQyxslwgcYzjK735NKsMAHFkp069gZiJDAAxW3lpYABx4K4BPj1CImAAsefs1z22iym+K2upJADyP5A6FL5I56G+UCEjPL3MEb7uuae+EEdPPLprEL7GGqm+/omAPQf9E74/sq6+PElXPaMirb0IiLG+AAAAALrB7b2Msq2+AAAAALzahL26+4QAMS++HGwAcQHWyj0RNywMAKIAAAAAn0T7vfBaJAB5SdTzvZGmrCwJCDwEEw2pAQQsERMA/AIIRAkP1BUFEgQvACMABFAED4QEARMGVAQEzDMTAiwDExoYAARkAwSsJRMRGAAEMDATAqQEDNQVBFwJBGgNBMwED+wVHRMFcAgTDXwJBKwVDyQxBRMJ5AMEdBUEwAQEyBEEIAkTDJgEBIA3ExNoAARQCQSgPQiEOgQUCQ/sEQkTGLQEBIAIBIwNBLQEBMADEw4IABMd0AEERA0TDrgDExMYABcT9AQTGpwBDHwaExucBRMSDAATGhAAFxpoDQSkHxMUYAATHagFBMgEExUgCQ/UKwkOKAQPFAABM4A/V3QCE+LEB1NAEU6+iDAEYtAghr6maDwE9B2kJTO+JUQpPsf4pr2kJTO+aHMqPngCsL3QIIa+jKklPu4dcL3QIIa+mPhbPDwA8QAW4BI+ArOkvWgjM775eQSMCbGkJTO+5sIkPm72x0gAcb1SID4+4flIAHUAAAAAcHtpDADxDIzjK71lenq+yzEVPt2LHL6kJTO+6I1MPU7NxFQAsQRhYz0YaAG+aCMzGARxQSaPvYV9XQwA8QBGv5q9lp5Xvg56wjzghphsAIRwPxg+GEYavmwAMQS+HAwAcZVEuj33ZTBgAHGITBk99PIXDABxnClUPbuEHgwAAZRpYXqivZrVVmAA8QCLIAe+p+lLvmWsAT74QCJIAPEEAAAAABwnHr6ThIG+sdHKPVwxLBgAE6LcAxMBxAMTAAgACJwICDgNDyQEEQgYHwRcDRMFzAEEPAQTCkwEEwpcAhMBCAATGhgABHgGEwFoAhMUGAATFHADBOwRCHgEEwNUBBMIAAkTAwgAEwlwCQSoOBMEbAQEtAgESB8EeBoEbA0EwBkPJAQBBHQNEwxMAw90DQEIQBYTDnQABKRjEwrgAxMT0AATFHQDBMwjExkYABMZ4AMTCwgAExEYABMReAATCwgAEwxQAAS4PhMNWAgEAAQTEkANBPRBExYQAASEBBMPQAgTFfgEExj8AwRMCRMZEAAEDCkEkBITGgAEBAgNExWwARMagAAEpCQEbBYESCQEzDUTFvgACPgKCAIADiwEM4A/UUwC+QzbukU+OIwFPDjAEb5y5Tc+/9VUPTjAEb44KYUYAPEAOIwFPIBbvrwO6jc+E/yOJADxBHLlNz40lOo9gOMTu8npiT4abIVIADHyMYc8AHGehO+9OdZZDADxCACAZbcO6jc+HOs+PACAZbeIRlM+qZODSAD0BQ7qNz54f7g98vy9vQ7qNz7XOgE+MADyN8g0AT7ABB27HSdZPg+noj26TdG9hj1lPqS75D3IeHm8yemJPjAq2DwM4t+9F+yJPgo9UT0AnyC6yemJPjiMBTyWFKW9aUHMAPEMAIBlt/jXPz62QP09AIBltzKFZD7iOuU9bH8qSADxCG4bbz0AQC64yemJPn6Ibz2Ap6C6yemJFAGxAIBlt8npiT6u3PLAAHGBPmE+OI7iSAATlm0BBJgDEwBcARIKCwAFJAMEGAQIAAQIPAgImEwIFA0IPAQPdBEFCGgRBJwMBMwMBAAICMQDBEwEEwUMAxMECAAEYBEEbDkP9AcBBEAtEwoYBxMGCAAELBoERBETBlgDDyQjCRMItAQTGQwABKwDEwisAxMaGAAEJAMErC0TDBgABOBaBPQRBDgREw2cAwSYFRMOVAgTFFQDBMhIEw8YABsP/AMP3AMFExDUAAzADBMW9AMEeDMTEcAABAgaBPwDExIcDATcCATkAxMVXAgTFgQAExpAAA68Aw8UAAEGvCHxBHLltz5WqOo8AACANATTtz6KK/8MAHFet7c+yFsFDAAxSRqwDAD1HH+74L0iGbA+WP4LPFPn4L1Yxrc+j7UaPYCkAbstn7c+gMcaPQAAgDQkia88ACJ9/QwA9CFR5uO9SA+dPvSvBj32POe9O1qhPsABiD0wWbm78EqvPj7WRT0AAIA0PO2JPq7J8jwMALHIWwU8uhilvR4+p4QAsTjAEb6P2ps+gLe/PAT0NTztiT5zJpA8plcNvjztiT6QD9g8quffvTztiT4scm89AKygupF3nz6UxoU9AACANI9NoT6JDIc9AMy9uZRvoz4ZeoE9bAA1DrhUDAAiSlucBDG3J4t4ADENldBUAHmEBm89AFAuvCEI9AsIeBAIkBAIoAMSFtsDIwAWTAITAAgACNwDCPQDCMQDCBgMD/QHBQigBxMNoAcEmA8TAigCEw4YABMOJAMTAggABNgrBDBVEwQYAATIBxMJzAsERBUEAAQEtAQEzCsTCwgIBCQHBNgHCJghBNQdBAAEEwksAwSgDAQADBMJCAMTChwFBPAPEwoMBBMUGAAEqAgEgGIEAAwTFkQDEwwIABMScAEE0EAEDEQEAEcTEJgHEwwIAAgQHhMYvAQTF7gABAwMBBAABFQHCLgDBLgHExSwAATQBw+sAxUTQiAG8RCu1Yk+wJjWvZK8Eb7BPHc+FVumvejirL1kS3k+3sGzGADyB058hz50JqC8OcARvq7ViT6MAA+8krwMAPEAsm/LvaItqL0M6jc+GYHQGADxBHtUdj5eG4+9AIBltwzqNz6okSAYAPUAtrhFPtBbBTySvBG+1CmFDAAxkDGHDABxoYrvva7ViQwAMTb1oQwANbGLtUgA8iv4w2G8xkppvXLlNz4AUHK6crCqvQeNgz4AwHc5AACINAzqNz7gl0K7AIBlt3LlNz7QWwU8DEO+vCBDbACxAIBlt67ViT4hnIhUADHH1VlsAFIAgGW3eDMDDSQUDygDBQhYCxMUPAAEHJoEfCoPTAMBBEgDBKAlEwd0ABMHsAsERCUENAMTBiwDEwMIABMJDAAEYBMTA6gCBFgPBIQGBEwHEwxcAwTMJASQBwTMOgS8QxMGfAIEdAsTEEwGEwcIABMOfAMTDVADEwgwAAhwAxMSHAsTEuAGEwkIAAicGAQsBxMMoAAEzBgTCkADBJQGBIRTExAcAwS4AxMOYAAE4AMECAMTEGwAExGgAAQYAxMRGAATEhgADAIADjADBrAOccHSjT67HuEEA2Ku1Yk+gJYoA/EEiuKPPhy4uL05wBG+xBWiPj540iQA8QjfFaU+qpnIveQmr73guY4+gjLYvWaQpsgCJrgUNAPxAK1qy71rKai96ESXPqtSs0gAcdutlT6egbQMANPY8oo+YA1su5K8Eb70pAaxkrwRvmh+rT7gKGFsAPEQTdGwPgF+Qb2YX8i9i2O3PmGZ9LwAgGW3/wOpPo/itOACcacepD4bUbgMAHFUNZA+1EHGDABirtWJPjaMWAMirtUQB/EIdvihvbOurT6AgPy5krwRvmeVrT6EeAVsABO9sAZT1I/Qvbp8B3Gc4OO9ori3yAaxAIBltzFwtz6DF8qEACJTGdwHMSy94PwAIlSgcAMicYi4B0gAgGW3sA4PmAYlD0wDCRMSWAMTEpgMEwEIABMTGAAEDD4XAlgDEwLAAgSADgR4BhMCZAMTCwwAEws0AAR0RxMIlAMEq9QTA8wCEw0YABMNbAUEiBcIUEcI3DIECCUE3AITBbQCExHEAwQEAxMFBAMENAQEwCQELDgTFKAAExT8AhMICAATDMgAExPABhMKCAATC4wDBKQsBCQcBNQOExMMDhMLCAATGDAABHwsEws4ChMX+AATFfQABCAICLgXBNQyExVwDgToAwT0FwwgJRMYAAQElAsEHAcI0DITGyQABPgSBCQEBDAdBBQECCgTBMQyBIgcDAIADxgEARMzyAHxADDRhD5kxdC8o2GGvn7nNwwAMUijXgwAcaiPJbuzwGYMAPQlL/AFPY4tc77ENUY+7G3mPOtUd74D6kY+CUjxPOP7dL6PRlM+7oaDPUzDEb4q0IQ+sFnWOwwAsbL5C7y6E0W+f+OAYAAx89xAHA9x8LrbPDPKU2AAcWTF0LyZGRIMAHGTWww9H6BwDACxjv2OPUzDEb7Oxns8ADFMwxEYACICUAwAcXLlNz7ZulQkABNa+QAP6CNFCFxHCHQxCNQKBFwSBDQxBBQSBBAAEwpIAwTsBhMMEAATDJABEwR4AgRAAxMMTAcEtGsTEBAAExC0BgTsBggEBxMHJAAEXAoTB1QCBEQSBAQxBGAHCHwjExBYAwTsCRMLPAATD5gAExAQAw5UAg8UAAEzgD8/2ADxDKWvrT7Uqfe5OMARvjCcrT5bu9C8OMARvqk4p9gBcfhAcb4PrpsMAKLAwo++DNibPqyzxAwxy+qlGABxOMARvqIGrAwAcW7HJ75BOJoMAPUobGqRvgg0lj6Bv6a8QMCRvkNolj6zp5m8UjCQvjymhj7MQnU8OMARvsvphT4fmce86ZqOvoIyhlQAMRQfh0gA8QSKTZC+L9GEPlsU1js4wBG+Tf+FGABxDsqPvkCohbQAMWN2jiQAcY4ADLytEUUMAKLtmMm8XIiEvjXSTANig1+GvpxiPABfL9iLvnKYAhwI6BAIaAIIqAkPkAkBEwX4AQQ4FRMC5AUEyCETAnwFBIQmEwxwCxMCCAAIJ74TDzwABMgPEwL4AQgQLwTYCRMHpAUTAwgACNgJBMwJBBwJBMwJFwqECRMIOAATDYwFEwgIAAQYCgSEAhMLhAATDyAABFwGEwtcBgSUEBMO6AkTDAgAExK8AgQYDQQ8BRMU3AIEYAkEYDgTEhgABAANBPgdBKwQDAIADgwDBpQM83K5x4Q+J+zkvbLahL5eiHs+GqPSvWhvhb65x4Q+SynkvXWjhr65x4Q+7jnJvcLDEb5vS3k+AsKzvcLDEb7tJXw+GqPSvRYxh75+5zc+i4AVvcWjV75+5zc+1DAVvYfHWr65x4Q+PtP/vGiGj765x4Q+odECvcLDEb4TXng+9utzvcIwBXFkxdC8RhwSPAVxpEb2vPYALwwA8QRkxdC8aKNevgMgez4kGoC96J+LnACiPGf9vIZPj77Nx3gFMcLDERgAomTF0LwfBIa+NOLMBcSm30C+gJN3Pj4+EL0kAHHccN+8hsyJMACPfMXvvCb/jb6UDAUIjBMTD1kBBDAWEwDsBxIUCwAjABTQARMACAAIkAUP3AwFBJAFEwXQAhMBkAQEvCAERAwTAZACBCgAEwWUAgQYCRMQDAATECwDEwMIAATQBQikUARYBQTsAgTcBQTMBRMFbAAI+BsTDpwDBHAQBNhTBBwUBPwCBAgGBHQDBIQIFwgcAxMJIAEIxAwE2AUECAkTC8AAExBMAxMQMAATCwgAExEYABMRWAATDVQAExQQABMUnAEE1BcEjAMMAgAPHAMBE2mEAfUQztuLPkBg973HRIS+MtKNPtoZ4b3awxG+xMmEPsEzyQwA9TAT5+S909mEvs7biz6Eofa9Ag2GvqsHnD4WXOu9E5uHvnRWnD4+2+u9HdqFvtAVoj7KctK92sMRvu1alT4KqNtUADED3QJUALG4x4Q+3vzavf6yYWwAcXQj5L0OooYMAHGEGru9+9qIDAD0SUrr/7zChY++6QSGPv7607yeMJC+UB+HPoDs0LziS5C+BQSkPteBG70LmpC+/YakPkZDoL0xKIy+EoCtPjBGYb3awxG+rv2kPvZEn72ugIq+6DCGPoDs0LyQAGKA7NC87AN4AGL4UNu80LR4AHHkhN+86sqJhABxNt/vvPb+jQwAcf4I+rye+44MALFMef28Ok+Pvr/9hZAAcdTKj77Cq5UMAHEvJJG+KDiaDABxcGeRvpqsmwwA8QTsv4++tnqkPmNZFr20BI++uJytGABi2sMRvsynSABx7naOvqA4pxgAP6c/cXAkBg9wAwUImAYI+BMIvBMI9AMEoAMErA8EiAMI9AwTIOgMEyAEBBMBCAATCRgAEwncAwT0DA9sCQUTC8QDBIA1D6ADAQTgDBMNBAYPuD8BBJwJBPQCD9wMARMGjAcTEuwDEwZAAwSsDRMTHAAE3CgTFbwABIwxEwpgAxMWkAkTFoglDzwtARMZJAAETCQTCsQMEw0YABMNAAcEmBAETAQTGuQAEw4wAAh8DBMPYAoTG/RvEw8IAATMVAT0DAQcBxMgMABTIAAAACIMAFMiAAAAHgwAEx6EHxMPCAAPPCkFCHgtEx7YBxMeeDoTEAgABFQpEx/EBBMSCAATIAgABJxLBD/VExYcDhMhRAEEjDoEiCQTIfgUBLRLExsQABMbGAETHtQAEx+AAASgJA7cBA8UAAEGcCT1JBtcqj4+y2+98H/IPY47vj66G0686nrIPXlBvj5YxMW76nrIPZYbvj64MQY96nrIPTAntgwAcWQDjz7LQoA8AHELpqg+dqN7DAD1qCIorj60Z6O96nrIPXrFqj7pU7O9VFLaPFGYuD7xQOS8dJ5GPOXJvT64MQY94na3PV2OqD64MQY9AKAkN2QDjz6xaoC9JAzHPWQDjz6yHrG98H/IPbQFoT7P4qy96nrIPVZ4kD7ho8W9DkwBPQg2kD54Q8a9AKAkNyMgpD6iULi9AKAkN8IEqT483LS9AKAkN05jtz7kkPS8AKAkNyRvtz5XR8q8AKAkN1vktz5chOo8AKAkN5LFt4QA9AWPea8+fMzavAAAeDRkA48+TlCWvZwA9Bm5K5W98DykO2QDjz7RTIW93FGaPWQDjz6w38G941oAPSSfkT4w+re9IAEx3h7DPAAIcCQPkBEdCJQkD8AEBQS0BASEBxMBLAgPkAQBBCAICJwEEwOYAxMWkAQE3IcTA3QHBDQLEwsUCARUHAQAFRMMmAITBQgAExkoAARYEBMFxBgTHRgABJRnEwU4EgRoJARIFQRkIBMOrAQTDrQDEwcIABMI4AAE8AQPWCANEwnMBBcTqAUTFNAEBEgVEwokAAS8AwjwBAS0ERMXEAETF9AAEwsIABMZGAAE8AQTCwgBBPAOExvcERMNCAATDugEBHQEEw8IAQREDxccEAAELFATEKgEBLAYDKAcExIEABMXdAQTE1wEBKBVBBw/ExUYAATABRMdxAAPPAQVBEAP8RA9Imc+ru3XPPB/yD2Agz8+5MlFPOp6yD3uAnM+xV1wDARiNAKPPvg9JARifPCEPpYkSAQ1dYNJDABxgIM/PpSD7jwA9RyAgz8+sEscO23pGD3mEHQ+8f6KveEN5Tw0Ao8+wNfBvaxXAD2+BoY+wleZYAAiUhUkBPEANAKPPmRlgL0uDMc9yZmKYAB1AKAkN0XkVAwAsYCDPz5U1q08vDE6tADxAMCr97kAoCQ3F1V2PqATj6wDYjQCjz5FILgDUzQCjz52AATP3oU/PmyRazwAoCQ3QA8FCCgPCIQRD5wIHQTQAxMG8AITAQgAExBgCBMQGAMEnAgEWA8E+CcI3AMTAiwABEgVEwvoAhMDCAATEvQDBPgCBEgMEwwYAATEAhMDaAsEDAQMkAgEhAgE+BEINCATB7QABLgDBAAZEwiECAgEJASsAxMLlAQEFBAE1BsEqAgTDfACBBAMExFkAAREGQgYDARwAxMUSAETDwgED0APGRNmJAzxCIttlT4VYXi9Xn1IPqCijz62MVq9NIdHDADyk0YZfb1Yjz4+mU2UPortj72GpTw+h3WuPoV5Vb0IrEM+6Ea7PrgxBj3yXi8+oKKPPtRlSL2HjkY+oKKPPsyvg72Z4Ts+cxmwPsA8lb23aBY+36OvPk2oeb0uaDc+oKKPPm3yiL21MDY+oKKPPhSHob3ffRs+RsWSPjywqb0AAxw+LAe+PrBYiDr8+Cc+Sp27PqClmTvsijU+uOK2PrgxBj0H2ngAsfPiJb28qUQ+y569+AbxDI0BIT7mE68+fnigvTE37D2Ag78+4JLQu6jYBdgA8Qjws669uI72PR3ykT7uv7S9pVL3PVMEvzwAYoSF+j2PSyQIUyzEDz6OJAjxCPB/yD2goo8+cOSBvfaEyD0hnpE+2gS4GARxviiuPudxowwA8hfDOr4+1vNNvPB/yD31U74+AgVKvFBJyz32Qb4+cPTFu/B/yD2RG2AAASQAEk0MADHYJ9NgADGEyLJIACLAAAEAEwH0AhMACAAPfAMRBHADDLASCHADExl8AwSUCRMBgAoTFBgAGxS4bwi8JwiIHASsAxMHYAMPpBIFBJgnBLAHEwpgAASUBwigAxMInAIPlAMBBMgnBNwPBDQHEwUwAwSMEwS4DwTAVwgYGRMXGAAENDQTBcAKEyAYABMgiAoTBQgAExgYAAQsPQS8GQjoAxMTxAcTE1gEEwgIABMJ6AAEoAcTCwgAEww0DBMVSAATDegGExY4ABMW2AYTDQgAExHsAxMY6AATEOgGExlAABMVpAcTEggABOAYBKwHExKsBw8YNQEE8EgE0DIE+AsTH4AwExMIAARUPgRcpxMVNAIE/CMTH5AMBMA9ExykAAQACBMYCAgEMAATGkAAExgIABMZpAAEzAwSEPcCCQIADhQABkwkoqCijz6+Nlq9borABPEI/+8lvQaqRD7y64Q+FBkGPb6tNT77HIAMAPEMgUU2PnGAfj5W9+082jE3Pi8GgD5GxAi9LPJEJARxArWDvQDhOwwAouXmgb3ohMg98vFIAPEA6ITIPRqnaD66MQY9bO/4fAfxBBQZBj3FQC0+qQB6PlL8Jb1ZzDg8AGJf+oi9mjHkBDHfyLJIADHQg0mEACLohCQIcRQZBj0w7flIAPEEp/0EPSjxLD5hc3M+y65QvXTkF0gAcT+Nob1zfxsMAPEAlLeuvWOQ9j0zAHM+oWdwVACEgIM/PjaL7jxUAPEEvPmnPJxcET5vU3I+0slnvZ0t72AANTDlRSQAk1xJajzi9eo9kGIBD2wEIQjECwhAFxMSVAAEiAcTAOACCAAMCLQQBLQEDPQLBGAEEwjgBwQMCBMDcAQExBYE9AsE0AcTCrQDBNwLBBgEBHgEEwaYAwRUOQRcHBMHTAcTGGgIExiwAxMHCAAIxAsEAAgTDpwAEwkICxMPEAATD3AAEwq8AwR8EBMVGAME+GAIYBATFjQAExboAxMKCAAEeB0EbAgTC2wIBEgEBPAdBEgEBHwXBFAQDOxkBFgLExGYARMSUAAEeAQPcAsBBKxbBDg5ExfIDwSUBAwCAA+sAwETWtwFMeKFP3AHcTDo+T3VIk0MAERPqLY9GAD1ECRBLT7ihT8+T9MPPk+otj0ydWs+x20cPSiftj3OcYUwADF4HIAMADHeRTYwAGJQSSc9Gp8MADHVzCE8AHGOM2k+55vSPABxUaaDPvzghQwA8QB9Y48+J5uEPU+otj0j7IRIAPEMkKw1Pn1jjz5OCbI9JoIoPtxojD5W9a89TBIpYABxYoAjPuWcDAwA8QAvSyM++orAPY2fUD7frh1sAHFUp3c+gOjfYABxRmWGPozkngwAcX1jjz7Kxq9sALF9Y48+WaWbPcriKmwA8RC3DLs9E24ZPpDpbD64URc+g9TjPfLraD737RU+hKAAbABicvElPqKJDADxDJc6Jj4RN/49cv5lPmxEFz5PqLY9mONuPoOXFAwAyH1jjz6fr7o9XsTrPawPCDwUCKwDCMQDCNAPCKADCDwYExnpAQQgDhMAzAUE8AEEVEUEDIMItAgE6AMECEoTAcgDEwTgCAQwGA9ICAUTBCADEwUMABMJAAcTBAgAExMYAAToIBMFMAAE7A8TC3gHBAAYCKwPEw4YAATkAwTYHQQ0KAR8Aw/oCwUTCngAEwtcBBMTTAQEECgTHRgAEx1oAwSIDwSYGwTsFw8kCAEEMAwEoAMEGAgINDQTDzwIBMxBEw9oBBMZRAQEkDUEnEEE6BMELAgTEqAHExxMAQT4MwR8SgTQAATQOBcWxA8EPD0THLAIExwUAgSkIQQMFBMaNAQE7DEEMEIMAgAETAIGAgAzgD9U3AHxEICDPz6qltg9AFAWN2yniz40LRo9AAB4NIrgVD5qSwYYADHKIE0MADEDlrb4BkQL1A8+DAAxzBb9JABxfWOPPpAzIDwAMXqYijAAogBQFjdw2T8+Wj0kADFVQ3kYAOIqn7Y99q9iPrfNBj4qn1QANTTKIVQA9QAxd/09ANbJOI87YT5plOJgADVQW3YMALGfPYQ9GVG1PcByhVQA8gsDlrY9YDlpPtNx/j23nrM8fWOPPgWehD0DlsQDMb++rwwAccnkbj7dlRR4AHH8n1A+QqwdeACxjQtuPgTTCz5bBV7kAHHnDxs+1ACKDADzHiQEGT7aC4A9iahvPlB+Ez4lkaQ9fWOPPoJvrT1lTqs9iFNlPrN1Fz4DlrY9nGYBDwAIFQgMEAjEPBIYRwAjABhkAwRYLAh4BAQABAToAwj0DwToKBMIhAwTCJADEwKMBxMQJAQTEGAHDwwIGQQABASILwToGxMOZAAEpBcTBrgCDEgYEwYIAxMPMAAEeAwTBlwDBBQiEwiEAwQkDBMRGAwE2A8TCTAACDwcCPQoExTcABMUuAQXCkQEBEgEBKBBDBg9BFQlBNwvBGBpBFQMBOQkBMAfCCxKCFBKBOBdBAgpBEg4ExngBBMZlAAECE4TGxAAExskCQT4MxMZEAATGfAEBGwwExcEAQwCAA/0AwEEMAgiOwWgD/IDVnf6PWyXvj6quIg9CI/rPfad9A9TCQEhPmtMD/M+WR3TPWB1vT4ruXY9OWurPczdpT6Aoco97RsVPpomvT5Hso093v8YPuKjpD7tLrw9Ix+jPQWPpT4QDMo9sB/jPSnauj5xhIk9UsknPsfkEGJSXC8+UctsAHEvb7c9MsW3MAj1OAAAgDQAn7c+XtYaPQAAgDR9Y48+9KS6PRm76z19Y48+qAC7PaFpGT7DdKU+4V7BPYQ9JD69/6I+IZyhPf5uIj19Y48+SFN2PABx12qtPWliqzwAoiv7sT0Afig+m+OEEHUf3C8+8WexeAB1DUqvPvrfRXgA8QCDW7k9uCocPiFxoz54hIEYAHEweJ8+FMqFDAB1fWOPPq4rIAwAssujmz0k3io+T42oVAA4EI83MAgTAqEBBNQoEwCUAghYMBIdFwAF1AYTAOwBCGAICDAEEgMjACMAA8wFEwAIAAQYBBMFYAMTAQgAEwIMBBMEBAQEMAQTCBgAEwjoCwQMBAScHBMGSAMEYBAEGAwTC5wEBAgmEw2AAASsFwSYIAgwIBMPZAAE9AMEbBATCRgABLBFEwdECwSUHBMSMAMTBwgABFgIBIQgBBgYBHAwBPQDBCQEBBAAExRIAxMMXAETG8QABLgHEwxsABMaGAAEZAcTDGwHBBgEExecBAQ8CAQQBASEFBMOSAATG8gMBDwQEw6YDwRUDBMU5AUEYCkEzBwECAwTECAABFAiBCgMExGQAAT4vQRsPARYPBMV6AAEMBAESAQEXAIEaBkOKAQPFAABM4A/YNwB8QDdMxs+kD/YvQUoMz7apxoMAPEQnixtPuGcCj4KOii+BSgzPuIS8z3q5Q6+iCMzPrwXAyQAcYgjMz7u3BgMAPGEBPyAPqyRBT52Jym+HYeQPr5CCT7d7yq+6I5wPt3KiT0e70C+iCMzPrq7WT1AHEi+NYJrPgAAAAD74vu9iCMzPl7K4z2QP9i93m2xPnB2Fj6QP9i9MOGOPryYSD16jUa+B/qNPhpXED6QP9i9WUSbPqTn9z09nB6+vJmpPiMQbz2iKkS+iCMzPgAAAAAOjC++x+qKDABxmEQvvlk9dQwAcbcfL74M3WQMADHNkynYAPEEAAAAALjkBr4xfq0+QNiROuIUKuQA8Qz7wOw9kD/YvbujsT7dIDg91gQ6vgY+pz5P3gnwAHEeQKg+xb3+JADxADYNsj5XUeg9PKIUvkIhs2AAcUlVK76x/5QMAHGuKRm+dziuDADyBvPbJL5ea6Q+xTQzPW66Lb4r+bA+tOcDD2AILg8ghQUTDmAABKAmD3gICRMFWAQEYAQTB5gABHgnBOQtBNgtEwdIBARgBAR4GASkGwQgThMW1AQEwA8TAywFBHgEBHgQEwWkAxMGiAAEeAQEkAwIkAgTDyQABNgLBDAEBGAqBCgEEwnYAwRIBBMRyAMEHA0PYAgFExCkABMVmAwE5C0IeAQESA0EJAQEDEETETwAExEcBBMKCAATHhgAEx4UBhMKCAAEZAAEsBsTDdgACMAMBJAEExkcABMPjAkE1EsTG1gEEw8kAATUQBMUGAUTESAAExxIBBMdQAAEHBUTFyAAEx6sAASQFBMfGAATH6wABLhSEx5AAAR4BBMbIAAfH8AIGBNOhAQiChtUBPIP9iczPl8EBz6CGoG89iczPgxtIz6Xepy99iczPhwyqARiZSwzPlnZMAR14G+xPta1HjAA8QTVOfQ9ghqBvLQ9rj73xSQ+LJ5QPADyCyX+Jj6vp4K9ZSwzPgBFJz6KN3q96LlqPr2l8ARinC9tPq3D0ANxTQ2yPrQAH1QAcaIRST5GAAEMAGKHja4+RloYAHFze2Y+jVUcGADyAzqUiz71xyM+5M5vvaKWjT6NdcAEUzjjjj6FIAViTfqAPvn85ADyD6u4rT784Ak+9DrYvVw/qD4b+Q0+Il5dveOjsD4/U/wAcbLWrj6UHBFgAPIDGwKlPkUBGD5ARmO9COGmPmFVCAVIsEObPpwUCEgMCJwQCKgICGAICMAcCJAUEhEjBAWQBhMAUAISEwsAIwATEAMEuMUSBAsAIwAELAQP5CgBCGhSExYoAASsDxMBFA8TDxgABKAPEwFoBwi8UgQgKQQIFQiQBA8UEQETCpgAEwssBARgBAicCAQkCRMIWAATBuAAEw3cBARknQ/AFAETECQABPwQEwk4AQjADATcBAQgEA+oDA0E/AMECAwE8DgEQAgTGNQDExAIAATAEBMZfAATE7ABBAwgBKQVExXIAwQcIATgGRMQwAEIAgAOFAAzgD9LTAHxAN7iHj4EVNS9ovPKPZy+GwwA8huIIzM+B/MNPsZ3J76DgtE9frgMPqirHb4AkJE3BOIYPinI470AkJE3dgcwAKIAkJE3CLfDPIFPDABx+aIKPr85KHwHMU6jA1QAIo4aoAc1NeP7DAAxlZApJADxEGoQhj181kG+OG3IPXwDbz2uJ0S+jhozPmJpmT31kzR4APIDLmPUPLIK670AAHA0UMuXOwRUbAABVAt0VNS9RESsPAwAsRj1Gz6YpjY8AqYuYABxAFOROmcTKlQA8QQAAAAADBkjvocDuD1I5jY9AAcnYABx8HtaPP39GAwA8woAAAAAMRoMvlWeSz0AAAAAUboevuYShj2KVQEP3AcVCMQDCHgUBAAMBIgHBKAHCOgLEwlAAwT0FxMBfAITEhgABHgLEwLgAgjEBwiULwSoKBMNcAcTAwgAEwTEBwTAJwScKA8MIAkTBtADExCAAwQoAwSQKAR0AxMS+AcTCMQCBBggExFMBgTMBxMXcAMErAYTCdQCDxgQAQiUBwRkLwTgDATEBAyUAxMNiAAEnAwEdBQEMB0TFDwHEw4IAAgkEBMP7AATFrQABFQYBAw2ExgcAASQBwSgEBMYAAUOdAMPFAABBogD8QwAAyk+JtmKvR/9xj0a8h8+iCyBvD89vT12tB4MALGOGjM+ycYkPieWUEAD8gNO/iY+iKeCvYgjMz7Q3h4+/krEAzHEZxwMAIQBpg89egwbPpQD8QCO6iM+Fl2UvQCQkTfVXhpUAHEAkJE3ZP8GDACxjhozPvf9CT76nAZUADFbvhtIAKKIIzM+QPCXO/5KcANxjFmxPNmtQYgDMTeiBmAA8RCoNF49Diz2PIgsgbwAAHA0AAAAsogsgbwY5ic+pKMDSAAD9ANBsnGMooQAZQAAALL+SrgDQrKU4FoYACJDIkgAByQARBj1Gz5UAD99kSOIAzYIWAcTCNwDBHwbEwCcAgSsAwS0AhMBEAII+AYTGJQDExjwAhMBCAATChgABKgPBFwQEwvcExMLhAUTAggAEwMIABMM0AYTBNwDBBAABMAbBPQvBFgUBNwDBMQXBIgDBAR3BHwnBNRHBLQyBNgLBGQEBEwLBPgKEwuAAATQAwR8DwSkCwR8RwTkBhMUnAsEoAMTDmAICJBdCGQDExBkAxMSNAMEpEcTFEABExccAATsCgS8RxMVWAAE0BsEMAAEJHEEHAcEvAMMAgAOnAMzgD+WfAH1KBiNvz1IzQI9/NkuPrmfMT7oNtc8/NkuPjyeBD6YPQU+OdEuPlfW7z3PFN89OdEuPhiNvz0rNoQMAPUIIgWvPIyZqz3cBgc+fBqBvDnRLj6Fpx4MAIQagT8+V84LPQwAMURcRQwAcSv0Cj6Sf/sMAHHwpQg+IoEAbADyRxqBPz7jDho+Yd8PPhqBPz6WfiM+4p4MPi7QCj6C4xY+rzkmPhxOBj7tWBg+AfsaPqiZAT6inhQ+k6j8PRiNvz3PvWE9etemPRiNvz3ofzc8ABCON6NTnABxABCONzrwH5wA8Q2MOr09GoE/PgDN57kAEI43GoE/PkCBlTqMD6o8GABhvB07P+AYJABxiMlqPErt6gwAcdgaqDwxWBGcAHEan8M8pxQZDABxYRsFPd7qLAwA9G2Q8SU+voAAPqmcOj6g1Sc+XXwAPg63Oj4OCyU+ygEOPiGvOT7wLyU+WufDPdJ0OD4mXx0+wReOPYXGAD6A6Qw+0m/GPRiNvz2lXxw9ABCON1m+7z0A6FI4AABwNAlfGj58GoG8ABCON0hxHD58GoG8Dp8MPRqBPz4KDP09zABxGjImPicq/rQAcZDxJT56e/gMAHFERyM+zoPADABxJlwiPvlrugwA8QwOERs+tQ2KPX3PND4YNwI+ABCON7bDMT7PWQEMAPUEZmoCPoC35j3k1L88EEMEPjxg02wA/wavev09AMjSOBqBPz4cCBk+pReAPSDcdhwTEbUCExEkLhMACAASEgsAIwASJAQTAAgAD2AIAQQgBA9IFAEPYAgFEwu0BASkBARgCAhUCBMNwAQEeAQTAlQIBKggEw7YAxMDCAATBFwDBFQUEwSEAxMRvAAEVHYEeBgIkBgTJGwIBGB0UwYAAAAlLAsTBggABIRVExTIBwTAIBMWBAwEnAwTB2gECPAgExkkABMZAA8TBwgAExsYABMbKAUTCDAcCPRIDxhJBQh8dhMWQAATFpwAEwgIABMmGAATJpjiEwgIABMxGAATMch1EwgIABMqGAAENJ5TCAAAAClsahMICAATJyQAEyf0DxMICAAE+AUEEAkEsBkEmAkTDFwKDNQxExwEEBMNCAAIHF8TDvQBEx4cAAQgoBMP9AETHeQBBPwsEx8QAARoJVMQAAAAIAwlExAIABMiJAATIgAGExIkawT8CRciEAATIxQCExQQAgRQFQTAbBMVIAATI3ABEyNsARMcIAETHbgABPyfEx1EARMpGAATKawAEx9oAQQY0hMphAETIAgAEyvIAFMrAAAALAwAEywcdhMgCAATLhgAEy7oABMhDAATItQDUy4AAAAvDAATL+QAEyNQABMmEAATL0wAEyMIABMs0AATLDgCEysAdxMsOAATMRgAEy1cABMuXAEMAgAPDAcBEz+wA2LYQPY8gBrUCTLsRCIMALQQjjcAAIAxMEpqPAwAMSSMEBQF8g8IZgs9AMlXugAAcDSugo49WCQ5PAAAcDSAg789NJ18BsQAAIAxgBqBvBTnJz4MALFWjiM9dUjdPKho9kQF8gMAAIAxEnUSPg6Xbj2Ag789jEv4BWKAg789BhRgB2KAg789KsSoB3EAAIAxuM81bAdigIO/PT4ikAdigIO/PV3AAAdxAACAMchMU2AHcaJPzTzvL3YMAHHKXZA9V5uaDABxGqCiPS8kHvwHDyguBQh0EQgsEQ/sDQUPZAoFBFgKBBBWEwK8AxMHXAUEzAkEXAUTERgAExGsAwRMCgR0BRMJTAUTAwgABOANEwrIChMFCAAEHB4TC0AFBCARCNQNDIwVEwYEBBMMNAAEiAoTB1AEBNgVBBAGBFAKEw90AAT4BRMJhAITC8QADHAKCIAVBGQKBPi+COwlBMAmBIQEBAAKBLhxExIEAASICg7kAg8UAAEzgD9I+AKiAACAMdD8Nbws3lwC8gMSQlM9+tkuPgLLqDzO+9w8+tlcAmIayQI9LN4MAHGVcA09Gxyr1AJxQWAGPTb7pgwA9Qz+MHE9VK5SPh22iT0IEak9cr5WPspdkD10m5o8ADXEIIQMAHFHnVY99WuqPABippVMPYxVSADxBBrwdD1jTFs+gIO/Pd5mkD0HFloMAHG7hIg9LDw+MADxEAIdgz2GmoE+H1CBPUCZsD1siYM+eR5lPUqbjj3rDagwAPEEX5KBPVq7nz43kW49iLmiPQ+DnTwAce12cT3puZskAHGQsJE97WJrGABxmKKAPfDihxgAkwIIlD0GcoU+hEUEDwgRIRMLPAAEOBMTAMQHEhYLAAGoTRMPDAATD2ACAbQRA3wCEwAIAARAAw/kCBUEXCkTCfgQEwOcAhMOEAATDuQCEwMIABMVGAATFTQIEwMIABMSGAATEsQCEwMIAATkCBMKNA0TBAgABIQZCDQDBCgDBOQDD7ANBQQsMgQoQxMIdAcEYAMTEWQABLANCEADBBwABCQNBKQ9BKQNBBhKEw90ARMQnAMTFzAHBPAQExMYAASEBxMQXAMEVCkEKC0PZAMVE1FkA6LYBwc+kPyAvLziQAO1NtUCPbziLj6yph4YALGKOvQ9kPyAvDo8roACMaMkhCQA8QSAg789+2oNPUsYqz6Agz8+wtYLGAAx4QEfPABi2hFJPqFUYAAi89k8APEA/q8lPVbfqj7B0u89OA3fMACxgIO/PRVlkD0RGVpIADNUYkUYANE/PjZEJz1iozY+nFMcVABidZSLPkNYYABxAH1mPvQYERgA8QzOAqU+eWkGPs5RPD0DGqI+LqL7PQaMHz01Qqy0APQBx7FWPQxpqj4pnwQ+ojwFPvAA9QDHDJQ9BHSFPtryCj6qgPt4AHE1s0s9fnQzkAD1ANVXQj3KRjQ+96YIPjt8ADwAouiRgT0JuZ8+lgABABMBVAEBABUDkAIEwCASFAsAIwAUsAoTAAgACHADCMAgEgYjACMABjQDBIwxCMgGCKADCJAcBAQCExDMBhMACAAINAcEuAMEqAYTAbAGCJAMExOEDASMIxMBlAsTFRgABGAbEwEAAw9QKRETBSQBEwsgARMGXAQTF+wAExd8FBMGCAAPLCkFCBwHBLgYBAgVFwi4Cg9sjgETCXwAEwuQAQT8KBMUjAAEqAwEIEoE+AMTEPgDExCcABMXlAMTF3AABKhhBAwlBIRRExHsAQQgBxMUuAQI5CgENBUExFUTFWwBDAIAsVUAAABDU0dQSFMIhgGkKLUv/SCgBQIA4LI68ycMFwRgLbIdv7Kd774/98kFAL+/PxGg8FpabvAybB2ruXVL9CHe1r23tRV+bAmFEAg0AHC4BpQXDwYCABUPaQCWAAAAAEJMT0NLHQACAgAk622MAAEuCfQZ0N+4PAdaP7fAidm7LCURvsYMiDsAQDsyAPCos9aQHjwcc8U4Hom4O58CCAIADhQAM4A/jSsC8///LBr3Dz4A5FA+VJAmv7lrLz5oODo+sXcmv5jrMD6kM/o989Asv6SMJD6HVgY+85Qsv1ycFj70gg4+vE8svwDwDT4TOEI+y+0nv1TR+j003UA+VJAmv73tZz2S0a49rDUmv0jqSz3pXoA9cxYmv6FAij0NBIo9cxYmv9eUrj2DbZM9cxYmvw3p0j0pWJw9cxYmvylg9z1SiKQ9cxYmv4QvNj5f1DQ+PHImv4QvNj459O49Nuksvw/X+z3wX4k9dXMtvw7fBz4HOBY+oAUsvxPg1T1SWzA+VJAmv04DjT1Kvgs+VJAmv9GGUj0ArO09VJAmv9vpCz20xMA9VJAmv+DTizyx2pE9VJAmv1g9sT3jzB4+VJAmvyj6ATzAMHA9VJAmv8s7Sz3AMHA9MRQmv8Gmyz1K2nQ9eAkmv9GD7j29toc9eAkmv15zCD4Hx5M9vQ4mv4QvNj6Y0rc9nTYmv4QvNj7AMHA9urEsv2q0+D3AMHA9x4otv9OarD3j47Y9oAUsv2tzvz29O9Q9oAUsv/ML0z3C2O09oAUsvywN5z39NgI+oAUsvzFU+z1ScQw+oAUsvxtCmz025ZY9oAUsv1igjT3AMHA9oAUsv1XkxT3AMHA9eAkmv4WV6z3AMHA9aQomv/+W/D3AMHA9jQ4mv48JBD6qPn09bhAmv4QvNj7AMHA9ZS0mv4QvNj6RXYo9Fy8mv4QvNj5QdZY9aDAmv4QvNj5csqI96TEmv4QvNj6E4qo9ajMmvw4BAAAAmwQPqx0FDzcMKRMJvQIESwQE5wUIVwkSDBcAATMJBG8FBLMREwEYAAQQAASLCARnDAirSQRbDASLTxMEDAATECADExC7BQQjJgTnIQQPBQQXGgSfERMStxUTBwgAExRjERMUcwgEtxEEDwkTEZsIEwcIABMSTwYEkwkTCJMJBDurExjvBBMICAAIqxETCe8JExqDBQTXQhMLQwYTGhgBEwz/BBMbEAATGw8KD299ARMuHAATLmcPEw0IABMsGAATLLsREw0IABMqGAATKmMQBFcRBMcMEx1PERMOCAATD3ABBLNCEw+PEBMgGAAEPxETD1cQEyIYAAQnERMPOxATEAQAFyMvBhcjVAETFnsQExIIABMhDAATIagBExNgAASDHhMhzxATFAgABHsREyCQARMWeAAEn30EYzgTF8AAEyQoAATTExMXwxETHhgABFMSBGcvEyoYABMqoxETFwgAEycYABMnCxETFwgAExgnBxMmCAITGRgAExrcARcnyxMTJg8SExtUABMpHAAE5xEXG+cRExvIARMsJAAE5xETG/gBEy4YABMuZxITG1wAEyjQAQSbEhMemxITH3QABNMTDowGDxQAAQmgBhS+oAZEVNH6vWQGRADwDb58BkRcnBa+lAZEpIwkvqwGRJjrML7EBkS5ay++3AZ0KWD3vVKIpHwGFL18BkTXlK69lAZxoUCKvQ0EiiQAREjqS73EBkS97We93AZHDt8HvnwGFL18BkQP1/u9oAZEhC82vrgGRIQvNr7QBkfRg+69QAYUvkAGRMGmy71kBkTLO0u9fAZEKPoBvJQGRODTi7y4BkTb6Qu90AZE0YZSvegGRE4Djb0AB3FYPbG948we5AdEMVT7vUwGRCwN571kBkTzC9O9fAZEa3O/vZQG8QDTmqy94+O2PaAFLL9qtPiQACLHitgABNwGRIQvNr70BjGFleskAHFpCia/VeTFDACEeAkmv4QvNr5ABkeELza+WAYXvnAGF76IBhS+oAZEjwkEvrgGMf+W/FQAcY0OJr9YoI0MAAMYB0G9NuWWqAAPoAaVEQ5lCgIIAAisBhMDfw8EcxwPYxgBBMMgBHcSBKAGBG8YExHzCw+gBgEIfAYTE3wGBPsOEwgYBQRMBgQDEAR/DwRMBgRfCwTnCwSvDBMVdAUECzUIk0QTDHAGBIcMEwzEBBMZGAAEnxgTDMgECKAGBLsQEw54BBMNCAATDxQAFxsQAATTFxMPhAYTHjQGD2QGFQRMBhMiGAUTEAgAEylkBhMp8AQTEAgAEycYAASkBRMQjAUTIxgABJQGExBYBgT7FxMjfAYENAgTJHwBBDQGExI0BgTjEwTfFxMTYAATJ0AABN8XExOQABMpGAAE4AUTE8AAEysYAATHFxMTRxcTJKsNEyWkCBMVeAATJBAAEyQoABMVCAATKhgAEypMBxMVCAAERz4TISwGExUIABMWFAITLTgGExYIAAQXbxMgNAcTFggAExf0BhMfIAITGBgAEx4QABce9AYTHiwCExoMABMdEAATHagGBOMpExzIBwyfGBMtHAEEyAgPoAYVE7EgCiLgM+QL8QBuLSa/4DM2PsIMwzzCtSUMAPIDwDBwPcWxLL9klPw9wDBwPW0OJABikopMPCWQJACxeklZPeEwLb8wuvgkAHHJii2/yJnrDAAitQowALGAO2Y5hHYlv8DlxRgAcawJJr84LUsMACI3FCQA8lees+O89Dcrv6UsMD77GUE9SzEtv6rf9T3FmCs9tZQtvxXN9j1M3Fo9dpktvzCcjT3AMHA9mgUsv+AzNj7osVi8Jmslv8CNATzAMHA9OZAmvwAAAABuqkM9OZAmv9vSRz2Ixh49rAlsAPFsSBsPvQqBKr8GyR4+QtnmvKaXK7978SA+UOEZPW01Lb+Ui/s9b+kJPS94Lb/L2449GBCRvJoFLL9xBII9y0o4vJoFLL/MjXQ9eBDQupoFLL/bam89rAgxPJoFLL/0DXQ9xpbOPJoFLL8GF4E9LrEnPZoFLL/7d4w9QsVqDADxCOAzNj6XY9+8A2clvwAAAADMIsA8bpAmDABiBH5KvTmQqABifrmsvf5ZaAHxbP8vLL3+xSm/khEvPg5XZ70zeCi/fBQJPsl7sL1LKSa/eOwTPhkyar3I4Ci/1qoKPq4Z5bxO1yu/7JoRPgfSAD0AQS2/BCgFPn4N9TxTVy2/omj2PW6B37z29yu/fLDdPZJ217zzAyy/6BvIPfjJzbyaBSy/9T2zPSbVwgwAcQK7nz2xHbEMAHG5VAg9yRqaqADxBPCkqzxXi4q9bpAmv2DLJTynA3EMAPIHAAAAAPjJzbxukCa/BJAlPhJ5rr1VwcwA8QDV9o+9q9Umv6b4Qz1R/qUwAPITmJWFPRBlrb3Hjia/Tv+uPTjksL1pgya/RufdPUCXsb3SZBQB8warLGa9Ek8ov5un+T0h5Wq9Xx4pv1agEBMB1AIEYxMILyQEGAMTEIwDEwAIABIiCwBjACIAAAA0DABTNAAAADkMABM5KAsTAAgACKsTCNANEgUjAAUvKwSTEwirEwiTEwg7IAgXLAg8DgjPEw+fEwUTBAMUBMMWEwM4AATrFhMHVAATBAgABJ8rEwqoDRMFyAATDLwAEwwADRMFCAATDhgABAcwCHdIEwioDRMQCAATEQAGBGwHCOsWExBoABMUfAUTCwgAExYYAAT7ZQRTNBMXVAcTF4gAEw1UBQifLxMZHAAEeAcTDTwFBBAOExtcBxMODAATHBAABGAHEw5oBQgvvwjQDRMSeAcTEpQNBAtWEx8UAFMgAAAAMgwAEzIcBxMSCAAEkAgEKA0TEmwACMs8Exs8ABMb3AUExA0TIugGEyKkAhMUfAIE6AYEYAcEVx8TJgAHEyZUARcVYAcXFeAMExVgBwTQBhMoVAETFz8fEyoQABMqRA0TFwgAEywYAARMDRMXGAcTLhgAEy7YBgT0DQSbvwQzHxMYGx8TMCgAEzAHHxMYCAATIRgADJdRBAwOEyHAAQSbUhMyEAATMjgBEyFIABMiyANTJQAAADMMABMz2AMTIiQAEzAYABMwlAATIggAEzUYAFM1AAAANgwAUzYAAAA3DABTNwAAADgMABM4YAgTIygEEzOgARMzNA4TJIAAEyUoABM6hAETJQgAEyYYABc4HAATOsgHEycIABMpLAATKbQBEyosABM4IAATOJwAEyoIABMrrAETN8AAEysIAARrIBM2tAETLRgAEzUQABM1zAgTLgwAEy+8ABM5OAEEOAUIAgAOFAAGUAgiwI3oDSE5kOQHcr3AMHA9NxQQBgSQByIwnPgMATwHNNJHvZwHMcDlxTAAIawJ7AUXvmgIFL5ECETgMza+8AcIPAdH22pvvYQHF72EBxe9hAcUvYQHASQGA2wHRRXN9r1cCBK6JA6EyYotv+AzNr6oB0TgMza+kAcxyJnrqAAitQqoAAQ0CSJklNwNIm0O8AAEAAdEzI10vSwIRKrf9b3UCERgyyW8MAdHy9uOvWgIFL1oCETgMza+ZAki4DO0DiLFsRgABEgHRASQJb5gB0R8FAm+FAhERufdvTwHRE7/rr1UB0SYlYW9bAdEpvhDvYQHR7lUCL3YBxS82AcEeACEbi0mv5SL+70cCUSlLDC+rAlEArufvSAIROAzNr7QCUTgMza+tAdH4DM2vsgIFL7ICETgMza+lAlHeOwTvsgIFL7ICESbp/m98AdHomj2vbwIF728CBe9vAgUvbwIRAQoBb74CETsmhG+EAlEe/EgvvQJRAbJHr4MCghQCA8gFgUEBAMEOyUTAOAFEicLACMAJ3AFEwAIAAjLMwgsCAT8FQTIBxMBcAcPr1wFAtkZAggABDQAEwmABwRvIgQXKBMLRAcTAggADKQPEwIwCRMOfAATDugMEwIIAASHHwzIDwRcFgRLGwhvhgT3RAQ4CBMTzAATBqQGEycQABMnMAETBggAExwYABMcyAQTBggAEy8YAARbJRMGuAQTLBgAEyw4DRMGCAATEhgABLQHBEAQBLtBEwggCRMGnAATFTAAExWgABMJ/AATClQBExecBhMKCAAEQ0kTD7gIBKM4Ew4wABMOFAcTCzwIBDQQEw+sCBMO/A0TGowIBANFBKQIExcYABMSKAATD3gAExxQABMclA8TEDAQEx1ECAQcEBMSoAgTIBgABIAWBJgIEyIYABMitAYTEggAD7wPBRMmMAAEqBUTFNACEyfoAAQDORMYqAYE/AcTKaAAExgkABMayAATGigADPAVBDgWExq8CBMlzAkTJfAGExxUABMr6AETLOgAEx/UDxMtEAAEpA8TH9gGBBMoBIwIEyDwBxMwPAgEjAgTICAIBFQIBNAJEyHkCRMz2AkEWAgEMAwTIxQIBGgIEyM4BxM1WAEEUAgTI3gHEyQkCBM22AATJAgAEyUYARMqKAATKAgAEzUYABM1WAATKAgAEzMYABMzAAgTKAgAEzgYABM4nAgTKAgAEylAARM5WAMTKxgAEzoQABM6GAEIiygTL3QIEzCnKBM6JAETMQwJEzcQABM3NAgTMQgAEzIYABM6KAAE6AgTObwCDAIABEwFBgIAM4A/b5wE8h/gM7a+xKeZvJGqI78Ubri+JD+XvKxdI796o7e+AHyAvKe6Ir/gM7a+AHyAvJDfDAD1HKgy17xakiG/tNTyvkfbKb7ugvW+b63CvlBojLyDwSG/iVHCvgB8gLwKXSE8APEIeBEVv+Aztr54Mvi8zF8gvzb48r5NVRg8APGcz8YEv0zT+73ugvW+TlrOvtAMgryOYh+/1szJvuyKhbw6cSC/4DO2vtWMK737wRy/4DO2vuwUZr0xCRi/4DO2vq13hb2zyRS/zj7JvgB8gLySViC/egnvvgB8gLwmGPu+mTP0vhdyQL3ugvW+NPvzvk5jeL3ugvW+hC7zvu5IAb7ugvW+RXADv7yu573ugvW+Suf7vqi5gLwebga/+WndvtSagLwu4Be/UzvTFAFx5LEdv4Q50SQAcfJ+Hr9WNdEYAHHsfR6/IVbODABiNFQfv4GtkACxEEIgvxqy877BmqjkAHEWa/O++xrVDAAx/q36MACxyZUFv2on+b4gXIMYAHEd3AG/5CrQDABx1T39vku3oAwAMTTl+zAAUyRvBr/S0QETAWAGBBQPCMwOD6QPBQgsDwi/IgggDw+kHQUEVAcTBngACFQHEwIYAAGVIAMMBhMRKAAER5AXApQGEwLIBBMbJAATG5gFEwIIABMkGAATJFAEEwIIABMSGAAEEB0TAnAPBD80EwnoBwQPTBMVEAAEe4MTBdAEEx4YABMeoAYTBQgAExMYABMTmAQTBQgAEyMYAASYBBMFoAQTFhgAExa4Bg/4Dw0TBjAABIM7EwWIARMPGAATD8wDEwUIABMKWAETDSwPBHgHBH8jBCQWEwh4BwjnbQRAEBMQXAYTC4QHCHwXExi4AARAHhMLgAETGhgAExrkCA98FwETHBwAExyEBwR8FxMdEAATHbQAExBcARMe1AAEVAcENBITFcgAEyDEABMT7AETFxAABGdgBKwdBAgWEyIMBhMXCAATITwHEyAMBhMXCAAEFB0TJNwABJ98ExqQAAwCAA84BQwUPjgFROAztj4gBTF6o7cMAISnuiK/FG64PlAFRLTU8j4sBUTgM7Y+RAUEPABxeBEVv4lRwjwAhApdIb9vrcI+UAVE4DO2PuQER+Aztj78BBc+FAUUPlwFRNbMyT44BUROWs4+UAVEz8YEP2gFRDb48j6ABUQ0+/M+FAVEmTP0PiwFMXoJ75AAcSYY+77OPskMAISSViC/hC7zPjgFRBZr8z7MBEQasvM+5AQiga0wAHEQQiC/IVbOPABxNFQfv1Y10QwAhOx9Hr+EOdE+RAUxSuf7DACEHm4Gv0VwAz+MBTFTO9MwAPQF5LEdv/lp3T7UmoC8LuAXv2on+T4sBTH+rfokAHHJlQW/NOX7DACEJG8Gv9U9/T44BUQd3AE/UAUPOAURD/wEBQhYIgigFA9kFAUIoBQIOAUTExAABGAEBI9ZEyIYABMiiAkTAQgAExoYAATrRxMBxAITGBgABEM/EwFkAxMHGAAEiAUEU00TCDgFEwhEHARjQATQFATsDAR3URMLDAAE7AwER0kTBRgAEwjkAxMECAATDhgAEw7EBBMECAATHRgAEx2MAxMECAATIxgABBuyEwT0AxMSGAAEaAwEBA0TFxgABOs/EwQQBBMVGAATFcwDBF81Ewk4BRMJhAQEOAUIyAwTE6gGBDQFEwhEARMN1BUEOAUTCUAFExYYABMWaAQTCQgAExEEARMUjAsEwygISBUE6CITGYALEw4IAARMFRMbMAEXD0gVEw8YAA+oHAUE9BQTIDQAExIIAAzEIgQEGxMbIAATItQGBPwaEyMYAARXNBMcpAETHRgAEx/sBhMeCAATH2wBDAIADzgFARNdoAHxAOKcKb+omoC8qq6jvpCsKAwA8RAqM6i+SSf+viDkUL4GRuq+vjMlv2ynC72qrqO+cKcYJADxBKquo75meRC/AHSAvHZe4744fCYYAPK8U9WvvtuIA79meBW+WBfyvg4EBb8atQG+xLH0vsvZ8r5U1im+7IL1vrQk9b7ZwzG+eDjzvur1F78v0ba9qq6jvkJgHL8jJJG9qq6jvmw69L44bkC97IL1vuvIBr+omoC8EgHZvo2REL+omoC8HnnjvghkJL+omoC8dY+1vuHIBL+p0/u97IL1vgb+8r7kVhi+7IL1vigz8772RQG+7IL1vvRx875XK9W97IL1vuyr875BLLC97IL1vtS8877oaaW97IL1vgr+874mdHhIAPEDLPm+pFyDveyC9b5q6Pm+/ZuIDABxQET9voa7oAwAcY1BAL8UhLgMAHFHtAC/rhW/DABxkN4Bv/lC0AwAcR5zA7/iqucMABOuoQETAQgEDygKAQ/YBAUPCAUFBMwEEwVgAxMBCAAEYzAEmAgEmAkTCXwABGAED0wRDQTLQRMGnAMPYAQBEwVUAhMLbAMERAkTDUQJBFgREwVUAxMQGAATEKwAEwbAAgy8EAR4EQR3SRMQQAATCAgABHdJBA+TEwmEABMKGAQTEbQFEwkIABMdGAAESAMTCVADExsYABMbBAQTCQgAExkYABMZSAQTCQgABJAEBKwZBHgECJAEExU8ABMVxAQED2sTExgAExNkCQSXbhMTvAAEAy0PsCEZEw14ARMYGAEETBETGRAABOQEEw/YAATcBASABAzkBAT8JxMPOAETEaABDAIAD2AECUTL2fI+9ANEDgQFPwwEREkn/j5gBEe0JPU+DAQUPwwERAb+8j7EA0ThyAQ/3ANE24gDP2AER42RED8MBAEMAHF1j7W+OHwmDABxU9WvvpCsKAwAcSozqL7inCkMAISqrqO+vjMlP9gEREJgHD94BETsq/M+GARx9HHzPlcr1bgDRCgz8z5IBDVwpxhIAERsOvQ+qARECv7zPjwERNS88z5UBEQecwM/AAREZnkQPzgFRJDeAT8kBERHtAA/PAREjUEAP1QEREBE/T5sBERq6Pk+hAREBiz5PpwEMevIBpAAPxIB2WAEEg9IBAUIqB0E2AEEcAMTAEgCEhULAAFnkwggHgj0FQiXUhMcMAATHDgHEwAIAA9PTgUSGCMAIwAYTAME01IPvAkBBFAJBPAECDAWCL8xCPdCBDQAEwfEFA/8BA0ISBYTDjAABFgJBFQWBOgOBCgOBPAIExEUBQToJRMEWA4I91ITDCQAEwwMBARUFhMTGAAEDAQTBEQECFwJEw88BQTTPQSALAQsBRMWSAETCAgACB8+CIwsBFM+BAwEBKc9Ex3IDxMd9A0E0A4IJ0cIPBYTC8AEExfQAARDgxMS3AATF0wEExIIABMTWAATHrQJBHQCCAIADhQABmeuoeAztr7jXYW9S8uMDfRKvuboZb1kCxi/FLedvpySjr119Ru/tZSPvjRcl706OR+/Aq6Avj3wn70m5CG/opxivtSUpr1tyyO/urhDvpQ8q72uBSW/4DM2voKzrL3UWCW/4DO2viOY/DxgAGJgbiu9f8P0EmKw3/e8wGEME2F8Bte8OZIcDvFBvsRNmbyiqyO/kXmrvqjPpLyjIyW/lpCcvqwVtLzJ4ya/J2GMviAmw7wwcSi/Umh3vqS/0Lz/qCm/xvhRvmQVKL1GLCm/1rtWvmjW27xEjiqQAGJe4Y+9gNScGmJoL9+85GakG2K0zVe8j2oMAGIAjXg5kHUMAPEQq9Q0PthwJr83iEy+OAUjPh1fJr9b12S+W7kKPilMJtgAYpaNrjxkC7QTMVT1LcAA8jde8jq+z7LkPRv/LL+gy0G+yaTLPdcbLb+sykS+lEmwPecpLb9SNEO+hCWUPQQwLb8yZDy+v/9xPQQwLb+wlzi+pF7jvHMuCBtx2CksvbvFKcAAca4DZr26TSgMAGKsNFk9PTHgG3GP2O49fOgskABE6HrOu1ABQgBrxztoAYI2vjSU47yfN1QAk/j5Dr3RgCq/8CECD0QJCQ/kBAUISAQIdCIInBMInAQI5BoTJngAEybEBATMBA+wCQUPiA4FBLAJBIgJEwIQCARMKgSYCRMDpAQEM0sE+A0TA2ADEwQkBATQIhMFGAAIdAkTDmgJBAQOBIAJEwYEAAS0BBMG4AcEjCoTEewJEwesDQTfSwTcEhMHvAMTIygABIQTEweQDBMpGAAE1B9TBwAAACjEDBMHCAATJSQAEyUABBMHCAAIJ0MTFSQAExUABRMHCAATCJwEBMQqEwgwBhMXGAAEzBoP/AQJExTIBhMM0AEI3CoTHEwBBPgNEwwoFRMeGAATHnAJEw3MBBMO3AVTHgAAAB8MABMfNAcTDxQABKwqEx9YDwRzQgTrWwRgDw/AGg0EOAoEVBMTElABBGwTEyXwBRMYfCETHBAAExzkAARsEwToGhMmxB0TGQgAExoUCxMlWAAIfA4ENBATHvgAEyTcABMfLAATIMgOEyTwARMhCAATKRgAEynsDg7YBQ8UAAEI7AUmNj6YBSQ2PhQFRNa7Vj4sBUTG+FE+RAVGurhDPtQFJ7Y+KAYWPtQFJzY+UAUXPqgEFD7ABEewlzg+2AQUPsAERDJkPD78BERSaHc+yAVEopxiPlgGRCdhjD7sBUQCroA+fAZEtZSPPpQGRBS3nT6sBkTgM7Y+xAZE4DO2PqQFRFvXZD68BUQ3iEw+1AVE4DM2PuwFR+AzNj4EBhc+HAYUPjgFR+AzNj5QBRQ+gAVHXvI6PvgFFz74BRc++AUUPvgFRJaQnD7QBkSReas+6AZE4DO2PgAHR+Aztj4YBxc+MAcXPkgHFj7sBSe2PgQGFD6UBhLwZwUPv1gWEwUwAAQMDwSfPxIHCwAjAAcEAwR3PAhwCghPYRIcIwAB+BEIXBQTGxgABCgOEwBQDQisGQhMBgTsBQTsEw+EDyUIiAoEKAYESAoEWAoTBRAGEw14BATwEwgEBhMQKAAEFDcXBeAFEwXHSQhwGRMmMAAEyCUTBVQEEyQYABMk6BcTBQgAEykYAAT4BRMFAAQTJxgAEyfABRMFCAAEiAYEjAUTBggAExagBgTYExMGHAYTGBgABBwZEwbQARMHRAcTGjQHEwrUBRMLEAAEfCATC9QBEx2sCgToDhML0AQTHxgABKQFEwusBQTcIBcg+AUE+DYEXAcTIfgFEyHkBBMOCAATIxgABGQwEw9UABMhdAcTI4QBExFEARMkEAAE/CgTEXQBEyYYAASoIBMSDAAEJAwEiCMTFawGBONJBHQwBBQpEylkARMpcAATFQgAEx1EBwQcERMWLAETF1AAEyMkARMeMAATH/wFBPwHBJQUEyEYABMh6AAP7AUVE2PAAvQFZcm1PtGDar08rgM/Zcm1PqIR1DwMAPEQq/JjvdBgBD/og50+1KVgvbD0Cj8AAAAAbDY5vUSvHhgAcahVwDyw9Ao8AHFW78Y80GAEJABx0g9jPESvHhgA8Xjc8qC88ZgTPy7Aqz4Ae4C8T0MYP6s1qD4qr9C8cfAUP61viz4Ae4C88+AfP4TGfz5tYVW99vgRP0D1QT6zx0q9334XP6xuAj4Pv0G9qXYbP40Jgz1RlDu9VOAdPwAAAADcAhu9IWoiP4TGfz7azKk89vgRP/oSoT7+QmA8m0gOP2XJtT5JBkCEAPFpAAAAAOA+1DshaiI/jQmDPURlbDxU4B0/rG4CPh6Igjypdhs/QPVBPmaZlDzffhc/Zcm1PgB7gLxtQxU/7olTPgB7gLxc2SU/TzYOPgB7gLwiJCo/3GIFPlZpIb3EIR8/huyOPQB7gLz4uiw/2gaGPZ2+HL39liE/vgTxEXuAvKqZLT/aBoY96BziO/2WIT/cYgU+WLkDPMQhHz+6JQACyAQTBgwAEwZ0AhMACAAIRAUI/AQPUCYFCJwLCJgFEwHoBQS8BQQnTgRoLhMI5AMEMAsEx1IXCkAZDyQLAQhICwQ0GQQ8BQRwPAREBQRcPAQYCwTMDxMenAITHrgEEwQIABMH2AQTETgEBGweExIYAATcGAQjUwRgCwTDWRMG1AATE5wGBAgFEweYAwgMCxMXJAAEZ0EE3AoTCUQABOwEBKQUBGgUBBwVEwvkCRMMDAAEj0EEq2ITDdwEBCwFEw1EBRMOGAAERBQTDhgAExzYBAQkCxMOKAQTD4AGBFwFBEQUBHQGExeIABMUUAQTFewABDwLBBggBLwtEx+IBASQBAiMNAR4HhMgiAcTFwgABKwABIgZBNQKExtMAAQvcxMchAATHYwFDAIADrwECagEFL6oBETog52+kAREZcm1vqgERGXJtb7ABAioBESExn++VARErW+LvmwERKs1qL6EBDEuwKsYAIRPQxg/Zcm1vrQERGXJtb7YBETog52+8AQI5AQIhAREjQmDvZwERKxuAr60BERA9UG+zAQx7olTbACHXNklP4TGf760BBe+tAQUvrQEMWXJtTAAhG1DFT9A9UG+nARErG4CvrQERI0Jg73MBAjkBAFkAQZ4BBS9kAREhuyOvagERNxiBb7ABDFPNg5sAAPYBBS+nARE2gaGvbQECKgECHgECJgJD7wUBQioDwiwIwjYDwi0BA+oBAEEHBkEtAQTAswEEwQIBBMCvAMECAoEzAQInAQTA5gDCBQUExl4BATQAhME4AIPwAQdBIQ6BIQDBPgJBIAJBCQEBH9NBMwqExNQDxMGCAAEa2sEADMEGDMEsB0EwAQEV1IEjBQEIDMTCjQGEwvsAAzLVxMWYA8E+AkERBQE12wE+AkTDQgBBHgPBLQEBJwEBIQEBJwEBGA6ExCcBAQIBATULAgIIwSbbxMeiAAE+EETEhAAEx7gCA8EOQEIg28EgEATILgAExgQCQggKgTYAQ+oBEETgTwC9QS1BiI/WHyAvHhClT4GWCE/7jqTDAAxi6dbDAAx56wgJACx6fiaPkGXHT+yDvcYAPEMQZcdP+ifnrp4QpU+glcbP9hYxjt4QpU+OXoXMAAxc6e5GAD1MHNHGb14QpU+csYZP0jvMTx4QpU+mOoKP8q9ir3l3ag+BssQPzrsjb14QpU+6/IRP0cLh714QpU+5toVP+nkXTwAMSr4LEgAcebaFT8k57pIAIHr8hE/NpoNPcAAYcsQPxxcGwwA8QCY6go/O/8UPeXdqD7I1AyQAPL/Ag5d1j6IJwE/pAiGvdYxwz7uUew+8gCBvaCB2z4CBdQ+ak13vbZ+8T5mybU+pn1qvRKtAz9mybU+nALUPBKtAz/uUew+jZABPaCB2z6IJwE/75QLPdYxwz7q6Qk/XMJUu0CS0T7B0wA/WHyAvGfW8D4+Wfw+sk3hvPOE6z5yLuc+WHyAvNJrBD8WZOI+9vjbvIODAT/bc8o+WHyAvJoQDz+6EcI+BCQWvQjMCD8IrLk+3hRsvbiDAj9mybU+v/RjvdxcBD9mybU+zvDGPNxcBD8IrLk+DDHXPLiDAj8CBdQ+JKLtPLZ+8T4WZOI+6v6Tu4ODAT8+Wfw+3Kd8u/OE6z66EcI+YD2tOwjMCD9mybU++AExFT/2dQUCoAQIzAQIsAkIfCgIK3gTDDwABDgIEwC8Aw8wGhEIgAUSBjsABXAnFwAcBQ8IHwEEaAUEYBkTAjAABAAPBCgKEwNUABMHCAoTB6wECFAjBGgJEweIBRMKxAATBwgAEwwYAAQUOBMHBAETDhgAEw5UAARoDhMPGAAEKAoTB0AIExEYAAQgBRMHOAQTExgACAgFExQIBQQUBQQQABMUEAkPODgBDygoBQS0BAQgBQTcCRMaNA4E72sTEjgFCJA3BIgZExzUChcT4AkTFDAJEx0cABMdnAAEZA4THhAABBQFD7wJAQiwCRMhOAUEJA8PQCgNCKg3CKhFCEAoBPAUEyUQDxMYCAATGWgKDOAUBJQ+Ex6cEBMZCAATGhwBEyj0AAw0CgQ4RQg0ChMe1AUEUAoTJxAAEyCELhMqEAATKgAVEyBkFRMmGAATJigAEyEkAATYNxMqZA8TJBgAEyUEABMqMAATJQgAEyZ4AgwCAA+4CgEEEAZEZsm1vhgERLoRwr4wBDHbc8oYAAOoBBe+qAQXvqgEF76oBBe+qAQXvqgEF76oBBS+qAQxci7nYAADIAUUviAFRwIF1L6YBRe+mAUXvpgFFL6YBUQ+Wfy+8ARHwdMAv4wFFL6MBUTuUey++AVEBssQv3wGRAbLEL9ABkeIJwG/4AUUv+AFMcjUDFQAA0wGFL9MBkSY6gq/0AYxOXoXJACEc6e5PuvyEb/QBkTr8hG/rAZEmOoKv6AGRObaFb/QBkRyxhm/JAdEglcbv1QHMeesIFQAh+n4mj6CVxu/VAcXvxgHFL8wB0RBlx2/nAdEBlghv8wHMbUGIkgAATAHNFghv/AHREGXHb/YBwgQBggwCwgACwgoBhMFYQIELD0XACAFEwAIDgjgBQ/YDwEEmAUE1DUEoCQEDAsP2A8BD+A1BQQEBgQsCw/YDwEEIAYExAUTB6gAEwjMBQS4EwRMJARIDwT4NBMKLAoItC0TERgABOAFDwA+ARML2AUTE6AABHeGExQQABMUPAETDVQFExUQAASXYhMOVAUExAoE5BoTDzAFBEgaExbcBQSgCgQYEBMXcAoEp2ITGSgAExkABgRwNQT4BQxTdhMamAAEVAsfFBAGAATzXhMl+BkTFAgAEyM8ABMjuAQTFAgAEykYAAQYFhMUdAUTJxgAEye0BRMUCAATIRgABEQUExQwBRMfGAATH2wQExQIAAREEBMdrAATFQgACKAGBFAQBHAgExcMAARMBhMeNAAPyDUBBDQbBDe0ExsEDBMgNAAE+BoEuD0TIhgABBAvFxvQBRMbLAETJSQAEyVwBhMh/AAEBAYEuAYTIjQGEygMABMo/AUTIggAEyoYAAQ0Bg78BQ8UAAEzgD9sIAxiRs4Qv3ZRVAtiRs4Qv9vmqAtx/KwmvxBkSHNq8gODXRO/ph0ePWu2jD7Y9hG/1JaQC2LY9hG/ignMC/FNg10Tv/NMj71rtow+/KwmvyhwpL0AAAAAQzouv/1aiDwAAAAA+081v0F8gLz+ehc990cmv2q6Qz3IRf88ut4jv84kOj3ujsE9AFobv2Qaxjt4QpU+ockZv6QBMjw4DFLdFb/r0BQM8QgL5h+/dJwwPRBdID6yYBq/5DsnPWQbXiQAE7ZQDGKhyRm/Z+9QDGIAWhu/jj+kDPIvsmAavxPck71kG14+C+Yfv1uMmL0QXSA+ut4jv4dQnb3ujsE990cmv1Ubor3IRf88Qzouv8CpRL0AAAAAZMnAAPEEAAAAACKvMr9BfIC8JjrZPdhYLgwAsWDlMT52mh2/4DCfNA0xh1QoGADxBPY/dT6JWyG/iPtNPCi1aT7GCSIYAKJ4QpU+d1whv1/giA1idpodv/offA2xiVshvyP7M70otWkkACLZIrgNIswAAQAEbBATAFwKD8gFERIOLwAF1BMEyAUSDAsAIwAMjAITAAgAEiALACMAIPACBExEEiMLACMAI9gIEwAIAAgIJhISFwABVBoILAwITAYE5AsErAUXAcwLBDQRExh4JQTcCgSQNAxMEQ9ABg0INAYTDSwMEw0MARMDCAATBBgAEwv8BRMDCAATEBgAExAkARMFVAUEQBEEEAYTBvAAExPIAAScGQQUPBMVGAAE1AUTBtQFBJgMBPgQBAwhEwncARMJ1AUETFIErAYE8BoTCewKExgMAAQIFRMK1AoElAYE1AUTC3wEBNNcExDwARMPGAATHfgAD8QVARMQOAUTH3wKBCwbExAoAhMc0AwExAUTFKAEExW8BRMhOAITFAgACNQFEyL8BhMifAATFQgABN98ExswARMWqAATGhAAExogHBMdbAAEIAYEmAsPFAUdRGTJNT/oA0dDOi4/wAQBGACE/noXPUM6Lj8YBET8rCY/LAVE90cmPzwERPysJj8IBUT3RyY/8AQxIq8ySACEJjrZPUbOED+ABUSDXRM/aAVEut4jPxQFRLreIz+cBESDXRM/aAVERs4QP7AFMdhYLlQAhGDlMT7Y9hE/pAVE690VPzgFRKHJGT9QBUQAWhs/aAVEsmAaP0QFRAvmHz9cBUQL5h8/IAVEAFobP0QFRKHJGT9cBUTr3RU/dAVE2PYRPxAGRLJgGj9oBTGHVCicAIT2P3U+dpodPyAFRIlbIT8UBUR3XCE/CAUxxgkiMAAEJAAECAVEdpodPyAFT3dcIT8UBQEPCAUFEwaQBAR/8AEYQwOoFQRQSQSUCgSQBBMCsAMEBC8EC30EnAQIhAQEgB8EwCUPuDMBEwd0BxcGcAQTDrQDEwWYCgTQJRMMfAATBnQEDANcBLwQEwg4AATMAxMIgAoTD1gABMAKBOA4ExoYABMaNAQMPAQEM3ATCVQDEyIwABMisAMTCQgAEyAYAAQcBhMJJAYTHRgABDgqEwkQBBMSGAATEjwFEwkIAASgAAScFgRr9ATQUAR0JhMKSAATFIQLExQsBBMKCAAE5AQTFbwEBG9uCFQWEw1sCwQkCw8YNAETGiQAExqkARMNRAATGxgAExsYARMPeAATHHAAExwoABMTtAQTFPAEBIQKBKwKCPAEEyAkABcgKAAEI3kE8BoTIVgAEyH0BATjtQRkCgQkCwRcSRMjKAAEmB8EsBAEZBYErAoPFAUVE2a0AvEQEPcXPxjNtr2drKO+EPcXPzAfbT2drKO+OGIcP/UZkRgA8gM1WBo//r22vUytmb7PriY/W2wECvEINVgaP/wAbT1MrZm+oZ0pPwB7gLydrKMkACK2XWQKcYE1JT+slAtIAPEA3PwdP3mXtb3h34W+/oUeYADyBxBumr5dFyc/Jt+mvViUBr3LOi4/wqGYCfGQ92ohP1U7s73Yf1q+ulMkPzrAr73MVSG+rlcmP8aAq71Tk8W93PwdP/Kzaj3h34W+BrMiP3zDrDwKN5u+VAwrPwB7gLzHwJy+0OAmP5KFC73O95u+XRcnP0xDTT1YlAa9rlcmP4yGVj1Tk8W9ulMkP1r2Xj3MVSG+92ohP6r7ZT3Yf1q+yzouP4RNiDwAAAAAZdglP6yuVb0/xoi+HjM28ABxWJQGvUrINQwAcQAAAADIWzMMAHG9liu+a7ItDABxT6CLvrGcMAwAYs0fZ77MZTAA8g7KLNG9ZdglP1hnqjw/xoi+xzclP5lpHD3vq12+wMsEBTwJBPQkCNwVDxQFBRIELwABCAUPtA8BBAgFBGwKCIwfBFAJEwlAABMDiAQTBiwJEwaoAwTkGgQoAASkHxME2AQTG0AAExvkCBMECAATBxgABGN9EwSAAwSALwTADwToJBMLIBYEjBUEsD0TERgABHwfD3g4BRMGYAQTCnQJExTgAw+MHw0TEDAAExjMAwQABgSAHxMTxAQEE34IVDQTDawFDJgJBGwXEw/ACRMNoAkEuAsTGWQEEw0IAASQKgQ8BBMOMAAPjCoFBGg9BDxFBEdlBOgzExfMCRMSCAAEfEUTHTQGExSkARMb9AAEECcTFLAABJAPEx+8BATHYQQQABMcRAUERBsEEAATHNAEBGA+Ex0oABMdiAATHCgFEyH4ABMhEAAPzAQgFL/MBEQ1WBq/tAREOGIcv8wERBD3F7/kBETPria/zARH3Pwdv5wEATAAhBBumr6hnSm/2AREgTUlv8wERDVYGr/8BETPria/8AREXRcnv8wERK5XJr+oBES6UyS/wARE92ohv9gERMs6Lr/wBERl2CW/YAQxVAwreAADwAQUv8AERAazIr/kBETc/B2//AREXRcnv9gERMs6Lr+0BET3aiG/zAREulMkv+QE8QCuVya/jIZWPVOTxb1KyDVsAHEAAAAAHjM2DABiWJQGvcxlGABxyizRvchbMxgAcb2WK76xnDAMAHHNH2e+a7ItDACHT6CLvmXYJb/MBB+/zAQBEwKcBAQ0KQS/ZQioBBIDFwAFZAQEgGASBAsAAdgED2QOCQTYBAg8NAy8HwRoUhMJaAAE4AMTBLwDEwxoAAQ8Gg+oBAEEHAoTChADBCw9Exo8ABMaRAgMzAQEFAkEcA4TEswECFgkEw6IDQR8DhMHkAQEaAkExC8TExgABJgEBJgJExSYCQRYCQRQCRMWwAUTFIQDEwoIABMYGAAEkA8TChQEExWEBQS0BBMLDAQTGxgABCRaBGQQBP9xExusBATMBATkBBMc5AMEWCQTHpAJBGwaEw5wCgQQFRMfUAoTERgAEyAQAARkCRMRrAQElA8TINAAExXAAAhkDhMa/AUTGrABBBAFEx80AB8fqAQIExgcBRMd2AATGAgABJAaBAw3Ex1EAARMLwQ4KQ/MBBUTUTwC8gMonCk/AHyAvK6wo76wphg/CAgMADEHXRQYAHHArrG+M6ooDADySyY2qL4yJP4+IMUwPotN6r4FMyU/QLsxO66wo76m9Rc/IjxtPa6wo77QN7Y+AHyAvBYQFb+IeyY/AHyAvKPXr75hCwI/ZysJPqaB775TONE+AHyAvIB8Hr+eWFhCYrhRH7/yRAwA8wLHVR+/iLDJPgB8gLxWQSC/cLhCcaRVIL8EVMIYAHGYWyG/oqm3DABE3rgiv3gAImvdDABxIDguvGSQIRgAcZAZz7vEXSAMAHGwy8Y7yb8cDABxBpSuPIwHGAwAseR+/DwDyRS/gWIk8ADxBMSRtb6xAgU/sRnDPcK19L6mP9NsAHFnrx2/TI8QJABTPn/jvpYwBBMBbBIEkB4IbAQIxBIEpAETELgDEwAIAA9gExESCy8ABbAnBLQEEhkLACMAGTgDBFwuCJguCNQJCPwECPAECGATEgZHAAF0HwQIBQ+sJAEEvAkTBAQACOQEEwqsAA/wBBkPSCkFExFgAAQwExMEHAkP8DgRExY8ABMW0AATBAgABFwFBEgaD1QTARMV/AQEhBIESDQTExgABKQJBLAfExEQAQQoDgxsKQQEBRMK7AMTGSwABNwjExjEAQQ/gwwCAARAAgYCAAbQA/QV4DO2vuR+/DwCyRS/3yP+viDFMD6ETeq+vfYXvyI8bT2isKO+zEuEFRAVv+Aztr4EA/EMmpEAv5ruHD6S5+y+Wn0mvwB8gLyY16++IawoDABxHDaoviKeKQwABEgABEwDouAztr6QGc+7w13YOAR8AwR0TIR74SK/tKm3vqwDMbBQwgwAcZhbIb91O8kMAGKkVSC/grEMAHFWQSC/N0LOGABix1Ufv+RVDABxuFEfv7410RgAooB8Hr/ZpRi/CAiQADHwXRScAPEQta6xvlYNAr9nKwk+oIHvvt0ABb+xGcM9vLX0vjhkJCQAcbqRtb4bQdNIAHFnrx2/BJAQGAAfN9ADCAg0AxMMfQEEbAsE2CIIECgSCRcABbwMDDQSCCANDFgDD1QIBQ+cPAUTC8QNBCANEwEgDRMNGAAErBYTAQgHEw8YABMPAAgTAQgAExEYAARkAxcBZAMTAeQMCMgNExT0BBMU4AgTAygHExUQABMVDAMEJAQTBxgAEwf0AASAIxMYGAAE/AIXAwQDEwPYBBMTJAAEcAMTA5wAExEYAASADBMDzAATDxgAEw/0ABMDCAAIwBcEMBMTE6wHEwUIAAScFwRUFxMGpAMEoGkEDAQTE5wAExccAQTQRgREFxMYOAAImAUIAgD4KX+iAABDU0dQSFMHAAAAApX8LD702BS9LCCTM+sSq7mcu3s+1+z2sMA1uriKWwA/nrseMR56gz4QRAADAgAPFwQBEzP3BPIj/O/hPcN+z70/mOC/Ju1hPsN+z72We9+/pfXhPRw/v722rdq//O/hPYpmtL02vNa//O8YACKeuzAAcYpmtL2Ktt88AHSKZrS9jp/VDABBPY6f1UgARIpmtD08AEhfmKk9VAAlM9NIABQ9SABHw37PPYQABTAAdBw/vz2eu+CQAHE9M9Pgv6X1wABjPT+Y4L9a8AAMbwcInwMIewMIVwcTDzwABKcfBD8HEgQLAAnzCwR/KwQXTw9jAwUTBzMDBNMCEwHbAgQPFgTTEATrAggDAwS/SQR/BhMEHwsTBQQABEcgBHs7EwtAAAQvDARrJgTHFQTnAwhedQSPGhMODAAE8wsTCycDBJ80BKJxEw0YAAQoAAwCAA9oAgETNjwBw/zv4T0N48G9z6nbPxQCQb02vNYMAANoAgEMAAOMAhc/aAIBDACHX5ipvbat2j9oAgEYAANcAgEYAAO8AgEMAAOYAgQkAES9M9PgGAAUPTwAAzgCEz/sAhc9YAAXPTwAFD08AAOYAgScAGM9nrvgP2AFAQ90AgkIRAIIBwYIdAITEUgAExGfBQQOeAgrCgiDCQh3CQRbDgQPMhMBDAITBoMFBGctBPMOBGMTBFwCFwOLBhMEDAATCqwCEwccAgTDLQRbRwSucxMGOwUIh0sEI1gMjAITC1wABGMTEwnfCgQLCgRgAhMMaAITDQwBBL8FBHgCExF0ABMRQAAOeAIPFAABM4A/OYwCQybtYb4sAlO/pfXhvXQCAQwAA4wCV78m7WG+0AQBDABiirbfv/zvJAADiARxvQXGzL0knpQEE73gAle/pfXhvTAFE72kAgRUAAEYBQNgAAH0BAMkADK9M9NIAAPsAgRsAAEABQO0AAQYBRe9DAUBYAAEPAAD1AIiv2ZDAgG/FQjzEAgMBQ+MAgUISwwIvAIEdAIMAAUTBmgADKsIBOgEBMwECN8aBPcHD/8QBQjTCwgLEQQABRMMhw8PwxABCJs6EwkwBQTvFRMF7xUTBxgABJwFDzAFAQQPHwSbWgRuzAS7WgQjCQQwBQSYAgT3YhMPhwgESxATErQAD7ACFQSkBwP8ARO9fAQEsAITPyACU72eu+A/UAJFvYq23wwAQ46f1T8sAgE8BQRoAjU2vNYMAAPcBASMAgQ8AAEkBQPIAhQ9MAADjAIEPABEPTPT4GAAAQwFA6gAQT2We98YAAOMAhM/HANfPc+p2z+kBxETCLwCBKwGBAsoCLwHCJgCDxgFAQxDCwikBxMQsAITEGAEBBMLCLAHBLwCBJQHBK8TEwwMAAR2ngwvDgQIBRMG7AQESAUE5AQEloQTDf8KBJgHBEcdBCQFEwvwBxML7AQMdAIEJAUEnx0TD9gCBKc9BCwFDAIADnwCBmgC4gAAAADDfs+9vrThv6nkGAohFpiUBAEMCvUA1q3avwAAAACKZrS9t9jXDAAi+u8wAGIcP7+9dbswADVfmKkMAKGKZrQ9DrzWv6nkDABEvQ681jwART232NcYADUK0+AYAARUAFKKZrQ9ChgFcj0Fxsw9+51gAEQcP789kACDw37PPb604b/MCi89FgwKIAiMBw8ABSkEOAIEToITApgBExCMBwQ4BxMC2AEB3QsDsAcTCCQABDAFCCQFCAAKDzMRARMK0AQEcAIEJxsE7x8IjAcEGyATB6QCBAgIBJgHBBgKExD8BwQoAwR0AgS0AgSnEg5UAg8UAAEGgAcExAQiFpjwAQR0AgNkBCO91vwGBEQCIqnkUAcHIAJEvfrv4SwCAYwCBNAEEg6kDAEgBwc8AAFEAgO8Ahc9PAAEgAIBRAcEPAAxX5ipXAIEuAQikLVIAARcAgMoAwF0AiGp5LQABTAAfwXGzD22m9+ABwYI0AkIDzMI1yYImAwIDAUIvAcPAAUREwroBBMKUAkEyw8IDAUIvAcIvAIE+AQEHAIPJAoFCJgCBCQKCHQCBDcYBIACBNQFEw8ABRMP6AQE8zcEIxQPXAcBEwtABwSYDASLEATnTASYAgyABwQoCgRICg+wAhUHvAwB6AkxtpvfzAYDpAITPxQCI70W5AYDsAIBGAAD6AQTP3QCQb232NcMAAPsAgFIAAMYBQEYAAPUAgE8AANIBQEkAAPIAgEYAAMEAwQwAEE9t9jXJAADmAIBJAADGAUFJAAEVAADSAUBGAADMAUPvAwSCCQKCLACCMgCEwFoAg8YCgkEpAwEfx8EAyUI9AQEu0oEFAoEdAITC3QHEwvIAhMDCAAEi20TB8gHBPsfDyQKBRMPJAUEfAIEGyUEuAoEQAIE0y8E5AcElAcE0y8TELwCBCAFBIwPEw3MAhMQZAATDOQFBDdYBCAKBKQHBJACDAIADqACBjwFA3wEBEQCBJgHAZQOBIwCBHQCMfrv4fABA7AHASQABJgCA1AHVL37neA/mAcEIAIEOAIDSAABaAIDJAAiPQ48ChQ9aAIH7AcESAAyPQrTVAAHvAIUPaQCA8AAFD3AAAMwBQGcAI92EZw9+53gP7wMEQgYBQQwARMQPAITAAgACCQFD6QCBQgMBQ/jFAUTDDwABNgED8gRAQjIBwRgDwRUDARuhwQGtQTkBAg8BRMFPAIEsooEOzgE3AIMMAoPSAUBBAABBJgCEwnABwR8CgSYAgTgBwRsEAS+5RMNsAwE/zwPSAUBBGwBCAIADhQABzwFIXOpVBRx7Dvdv/rv4QwA8QC719m//HOpPmfmur19itUMAGKKZrS9gngkAHEvDsW9fO/ZMAB1ima0vbC7zyQANOAf0wwAFD0wAHSKZrS9UhTaMAAXPTAAFD0wAGUJ9ss910NgABc9YAAUPTwARMN+zz2cAHGFrb496vLWbABEZ+a6PagAk8N+zz3sO92/YAEBDPgRCBsbCDwFBCQBBIQBBNsbCPgRCHgKCGAFD/gHBQjUAggXGBMNsAIEQBEE4AwTDhgABAAKBEroEwUYAAS/FwQTOwSgFA/IAgEEnAoE9AUE1AIEyAIEVAUEdxgIyAIE7AwESyoE7AcXCdgFD+wHAQSYAgTQBwRUAQgCAA4UAAaMAjH67+H4EXG719k//HOpDACD7DvdP/rv4b50AgEMAAN0AgEkAAOkAgEMAAOkAgUkADRSFNoMABQ9MAADpAIEMAAXPTAAFD0wAANoAgEkAANoAgEMAANoAgEMAAO8AgEMAAO8AgFsAAO8AgEYAAOMAg/IBwYPjAIRD3QCNQhcAg+AAgUIYAUIZxoIuxoPjAIREw6AAgQ/PQ+MAikE3AIEFAMPjAIFBDMjCJgCEw+QCgTgEQwCAA+MAgkHGAUXPxgFAQwABIwCA7gEU73XQ90/lARBvery1iQAB6QCFz6YAgEMADFSFNowAAe8AgEYADTgH9M8AASwAhc+pAIBDAAEPAAHgAIUPpgCA6gAFz2oAASMAh8+jAINCMQECJgCCIACCAwFCAQNCHgKCAQSCAQID+wHERMK6AQEsAkTARAHExAYAAToDgQwBQ8QEgEEFAUEzBQE9y8TCLwCBFQKEwkQAAx4FASgDwQQBQSHLwTwEQSEChMKPAoE+BEEfA8TCyQFBEwKBAwFD4wCKQcYBRe/DAUXvyQFAQwAA4ACASQAA4ACARgAA6QCBRgAMVIU2hgAA5gCAQwAA4wCAQwAAyQFBDAAAbAHA1QAAYwHAyQAAeAHBAwAA8gHE76MAgE8AAOMAgEMAAMYBQFgAAOMAg+kBwYIjAIIOAIIsAcIEBIEyAMEWAkE0x8IyAIEjAcERAcEJAoIRAIEHAAEqBkERAITDPgRBNQWEwJYBBMOGAAEuyYETBIIKA0IQA0TAwQAEwjoGBMEqAwEZyAEjAIESygEjAIEpAcEjAITB4wKD4wCBQQoAwSUAg+MAjEEnBkhknLAAYG9lTvdv/E6jaQHYmPt3r/P8rQZYq1737+ScowCMYHz1gwAsYpmtL0oeN2/vV+NqBkxcCffMABmima0vay2DAA1uJ/VMAAxlB/TDABlZ+a6vZSKGAAXPUgAFz1IABc9SAAXPUgAFD1IAEfDfs89tAAXPbQAFD20AH9n5ro9lIrVHBIGCJgCD+gEBQgYBQg0EgiwAgjIAgjgAgSkAgS0CQTAHg8EEgUPmAIFEw2YAhMNuBQEyAIIjAIIpAIEa0UEiAwEwBQEqA8EgAIEa1oEPAoEgAIEkA8EJBIEpAcE2BITC+gMD5gCARcNTAMEJrUE2AwEkBkPPAUhD7ACABM/5AFXvZSK1T+wAhc/yAIBJAADsAIFDAAxlB/TMAADpAIFDABHrLbfP9QCBDAAFz08ABc9PAAXPTwAFz08ADU9cCeEABQ9hAADsAIBVAADmAIBeAADsAIBGAB/ha2+PYHz1pAPEghoAgi8AgiYAgiwAghUBRIKUwUFxBYEw0cEsAIEOAUImAwEQBITC4wCBJgJBDwFCLwCD5wPBQRoFwwwBQgHTQTIBwS8AgSLUQSkAgTYFARICgQwFQS8AgjsDASwAhMR7AAE31EE+AUTDsgSBPAFBLACEw8EAATwFAxXMQwCAARcAQYCAAawAiHP8sgggb2te9+/8TqNkA9hY+3ev5Jy3A4BeAUiknI8CgMYBQE8CmKUH9O/z/JYITW4n9UMAHGstt+/vV+NJAAhcCecBQEMACIoeEgABCQFAzwAATwFBAwABzwAAWwFAzwAAYQFA4QAATAFA7QAAUgFA7QAAWAFA7QAAXgFIZJyIAtPPYHz1mAFEgiwAghAHAiMAgi8AgioCg/4BwEEEAIEfCEIkA8EWBcTCAwaEwIIABMRvAIE2AEXAoARBCAaCEgFBK96EwToBwisIQhMEg+IFxEMsAITDmQCDJQhBGwFBHgKBHwXDBQkBAQIBFwFEw/MAASgCgTsFA6cAg8UAAEPsAICEz/kAUG9gfPWDAADsAITPxQCU71j7d4/XAJFvay23wwAMbif1TAAA8gCAQwAA/gHAQwABJAFB8gCBDwAAUgFA1QAAWAFBKQCBEgAA7ACBDwABGwFARANBJAAA7wCAWwABGwFB7wCD2AFHhMK2QMEUAQERAEIpAII1AIIsAIIWBIEYAUEBCEEtAoI8BQItA8TEigNBDAUEwHIAg/sAgUEkAoEgAoEqA8EEAAEHAUTBOwMBAAGDxAIAQQ8AwT0DwSwDxMKPAAESBoPsAIJBIgXBKQCBIgXBPwCExLkAg9gBSETP3QLBMgMIuUTHBLxAy8OxT0M79k/4aELv4pmtD2T4MAPAagKBCQA8QjDfs89kdfZP39+C7/Dfs89lKjWP/w1DTAANCCN1jwAMr2T4BgAYu0MtT2ui0gAcS8Oxb0M79kwAGLDfs89i00YAHGKZrQ9RrzPGABxima0PbOpywwAYmGkzj22T0gAYopmtL0gjQwAdOnctb3fidaEADK9lKhIAFLDfs+9kfAPAbQAB1QAFL1UAJLDfs+9i03WP3KLAg10JAh0Ag/kCgUTETwABAwFEwBABAjUAgi0BQS8AgzMCgRsBQSYJgRIBQQECASgDxMCHA0E0A8EDB8ISAUEqAoIgCQEpAITCvwCBFAkEwgwJwSoAgQAIARkDRMK3AcEZA0TEzAABDc0BMtDEw8YAASbLAT8Cg8bUAUEpCQIoBIE2z4TC2AABLM+FxTgAgQumwi/NARGnwQIAwwCAA68BQb4AgSwAjGzqcuQDwOAAgEMAAPgAhO/LAJBPYtN1gwAA0QCASQAA1wCAQwAAzQDF78QAwEwAGLp3LU934k8AAN0AgEwAAOkAgEMAAN8Axe/cAMBPAADTAMBDAB0YaTOvbZP1mAAQb2UqNY8AANMAwEMAAOgAwRIABe9SAAUvUgAj+0Mtb2ui9a/+AIFCOwCCKwSCNASCNtGCPtsCOgNCFALCAQDCOQFBBADBIAXBEqzCNwSCMwFCPgaDwAOBQQ0AwQMIAQEJQQwCwT0Fwg0Aw98CA0EkCwEOAsEBAYIDBgTCiALCMwFBBgEEwsYBASICATsAgQPTQR4CxMU0AgTD3cwBPQFBNwCExBIAARYABMULAMO5AIPFAABM4A/RfAFQ/w1DT9gBcG//DUNP2pKuj1Y+M2MGgT4AgRcFTFGvM8kAAT4AkP8NQ0/tAVBv39+CwwAA4wCFD4EAwM8AAQcAwGwCwNMA4E/rV23vbvTzFQAA9gFAQwAAyAGQb/hoQucACGT4OACAeAVNOUT2mwAAfgCA4QABEwDFD4EAwTYACUgjUgAAQQDBJAAMeUT2mwAAzgGAQwAA1AGI79+OQQMHBsPEAMFCNQCD9wIBQhnWxMWYAATFsQBBCwGD3szBQ8oAwUILAYI7AIIeBMIxzIIsAsImAsI+BATA9QLBIAoD4QTARMKHBYE7B0PNAMBEw0IBgRkEQSwCwT4CAQcAwg0GwT7RAQUKBMSpAYTDSgBExYQABMW7AIPbqgFBBARExNEAxMTtzoTDwgABGwGBDQDExMbMwSbeQwCAA5UAwZAAwNQAlc95RPaP7ACAagYAwQDAQwAA5AFBCQABAwJEz/YBRM/jAITPcQIBEwDATwAA4gDAQwAA+ACATAAA7ACEz98AwH0CANAAzK9rosMAAOgAwEwAHGtXbc9u9PMDAAD9AMBVAAD7AYBDAADjAYBJAADpAYBDAADdAYBDAADAAQBMAAD+AYBGACPakq6vVj4zT9AAwUIRAYEVAEEu3oTAJwBCEgJCDgGCHwDCHADBDgGBMQFBDgGCIgbCCAGCNAWBEADEwdMCQSwIwjvORMLKAUE1AsEpCMEBAMEGAkE/BMIJ2gTEigDExJgAhMFCAATFBgABOQFBAQzCPgtCK9uBLM1DEwDBIwGBDQGD1QhCQSsEQSABghXdwTrNwRMBgR0BgQzSAQYAxMRpAEEfAkEVrkEa1MEnAYMAgAE7AEGAgAzgD8wWAHE/HMpv4pmtD2+0MW/hAlxG6rLv/xzKUwMMRl00AwARIpmtL0kAFfDfs89doQJBDAAYuC/wD3pljAAQcN+z708AAN4CRLc5AVRv8N+z708AAN4ACLaszAAQeC/wL08AII1Db9hpM69j4wGAZwAJTeNMAARvTAAAhgAY703jda/VNUABCtLBAs5EgILAAEcKwjADgggBggkCQgoDA9wDAUPCAYFCIAeCPwOEw/MDBMPOAUP8A4BCJQRDEwMBBADEwWsAQQkDASQMxMKQBcEHAMEFBwE32AEUCYEbAwI5A4ItDUTDwAXBPgFDjACDxQAAQdEAgKQASI9N0gFk79hpM49j0/WP9gBQT3pltAMAAPwAQFIDgPAAQEMAANQAgEkAGXDfs89GXQwABS9MABh6dy1vdyJVAUBFAIxG6rLMAADvAIBDAADRAIEVAAivXY8BQSkAgEkAAPIAgEMAAOkAhg/RAIIOAII9AQIFAIIAAUIVAUIQAgIpAsISAUPRAIFCCQFBBgFBIQtEwLQChMO0AIEcBATAmAHCMQWCIgIEwM4AgRgBRMF2CYIPAUXBkQCBNAEBFACBPAbBDQIBMgyBAAmBEQLBGwOBLAoBIg1DAIADlgCBlwjBDAKAUQCIXMpmAcD/AETP0AEAeQGBTgCM3MpP3AEAQwABywCAbwHA/wBEz9MBAEkAAUgAiFzKSQAAWgCAggLIz17mAcDoAQEJAARvSQAA5AAMb7QxTAABYACArALRL0++M0kABe9JABPvRuqy1wjHgiUBAiMBw9MFgUImAIIsAIPaAIBBGwEBLgbCHgTCLgECPQNCIwjCOgEBEwAEwRoCgjcDQSoEwS4BA/UMgETB3QEBKgoBCwrBHQCBMQNBFwHD3QCAQREFgRQCgisGwSECg9cIyMBUAICFAcGLAIBpAxxakq6PT74zQwAAwgCASQAA1gEARgAA9AEARgAA6QCARgAAxgFAQwAA5QEAQwAca1dt71708wwAAOUBAEMAAMwBQEkAANgBQEMAAOkAgEkAAPUAgEMAAMEAwEkAAMoAwEMAAM8BQ/QIBII0AQTBMEDBNwJFwCIBARUNQ+YAgUIdAcEJAoEiBsEKBYIDAoEHAAP3CAJExAABQTwAQSsGwhQHg9YDQkPTA0FD0ANAQTQEwxEBwQ4BwRADRMLFBMEkBAEyBgPfBsBD4wCGRMkvAUEfARxQ7TQP0axRRgFMczaynAEUsN+zz20LAd1P4pmtL1qsyQAQb3M2sowAGLDfs89PZsMAHGKZrQ9bcu/PABSima0PYkIB3I/w37PvbR0PABHw37PvTAAF70wAGK9idDFPzz7AQGkFQhkBAg4BwiUBAhYCQhcAgisBBMEVAAMTskIcAQIfCUILAcIOAIIsDwEdBITCEgBCPwBBFgHBEAPEwsEBwQgIARACQRUJQ64Bg8UAAEJtAFTv4pmtL20AQEMAAO0ARS/bAEEeAsDtAEB1AgDtAEBJAADhAEBPAADhAEBDAADtAEBnAsDtAEBDAAHMAAE5AEBVAAPtAHRBKgBCMABD7QBHQNsAUQ9bcu/bAxBPYnQxQwAA2gDF79sAQEMAAMgAwEkAAMgAwQMAEQ9Q7TQJABBPczaygwAA1wDASQAAwgCAQwAA7wDASQAA7wDGL9oAwhcAwg4Aw9oAxEIXAMIsAMIlAUPaAMRCJQKD2QKARMIXAoEVB4EwBIE+CAEZAUEjAoEFDMIZDAPtAEgARAFQ23Lv7+8BBM9YAEB4AkDYAEBJAAxidDFJAAEtAEHTAUEPAciPWqMDgFMBQP8AQQcBQE8AATAAQM8ABe9PABPvUO00LQBHgicAQgkDAikDg+0AQUEkAEEaAEP0CIBCFgUD7QBAQSMAQgcBQQAGAS3VAQkBQS/WRMKrBETCvABD7QBFRMwiAUhsLKEAYE94trKP38mTZwBcTBPyT+38Ey0AWHTGsk/sLJsAUE9qprKDACxima0veLayj/672EwADT78MI8AEG9ME/JGABxw37PPdKrwgwAAVQfJCS3PABBPUDMvwwAdMN+z72qmspsADK90xo8AGWKZrS9+/A8ABe9PABBvUDMv1QAf8N+z73Sq8IsDhIIzAEI0AsI2AEI/AEPLAkRCKALCPQGDNgBD4gLARMJfAEEjAMEmBwE82wE4BsECBMI/BIEmCwElEMEyAMEsAsEoAsE/BIE1BkEHB8ELC0EpAUEnCQI0AsPRAIdBAgCQygkt7+cAVc90qvCvzgCAQwAcYpmtD1AzL8kAAGkITckt79oAgQYADI9+/A8AAOYAgQ8AEG9QMy/DAADOAIBMAADCAIXv7wCARgAA0QCATAAA7ACBGwARL3TGskwAEm9ME/JtBIP3AUFCCwJCCwCCEQCCHAQD0QCEQ84AgUPQAstBIQECDQEBBQiBFwCFwasEAT8DQiUHhMNUAQEZBAECA4EEAATDgAfBGQQBFQTEw/AIQ9EAiABIAlhJiS3v7CyeAcxPcDL8AEBUAkD8AEBDABD0avCvzAAF70wABS9MAAEOAIxbPFMMAASVPABAWAAAyACAQwAInzwSABSw37PvdGwAgHsCQOwAgHgCTTi2so8AAEsAgR4ADR88MJgAD+9VBpEAhMPiAQdD2wGBQjsHQiIBAiICwSQBgRQEgTUKwTEIwRsBgQcEA+UBAUETAIIcAQEXA0EFCEEqBIPfAQFBNAUBNwjBMQNBJQECHwEBKACD7QSGQfMBgHYASHi2qgGAfwBQ6qayj+oAVM9VBrJP8wBMT0wT9gGBOQBFz90AhM/5AFBPSYktwwAA3QCAQwAAzgCBEgAAfAGA2AAIr1ULAcERAIEVAAXvVQAFL1UAANEAgFUAAOAAg/MBh4IiAQI2A0IiAQPRAIFCCwCCPgPBDgCBLANBCACCKQ1BNA9BEQCBGQKBMA9BNgGBAQaCMAGCLwZDBwjBOQjEwjEEgR0Ag9UIA0EMC4TDZQEBFACD0QCGRMnlAfxALK04T/Dfs89AAAAMt/J3wwAcQbxQr5W7dXsCHEG8UK+w9jXDAB1AAAAMmDv4QwAMY4E4AwAuCTsQr7t298/JBbHPAAXvTwAF708AAEMAAM8AAEkAAN4AAEMAAOQAAEkABNCmA8PiB8VCAgCCHwECDgCBHgMDHglCCACCOwPCHwEDzgCBQjoCgT0FgSICAS8EgQsMBMK7AEEhAYPgBQBBJAbD5wMKSUeyswBIz7OqAFWBvFCPvrAASay/fwBF7LwAQQwABe9MABmvQAAALKCCAIEMAABJAADbAABDAADVAAIMAABDAAPUA4RCKgBCIAICMwBD+ADEQTUAwRoERMCOBQPqBgJBLgKBPwdBKABBKwKBIgKEwnAAQggSQ+cDC0TNowDIgoFUANTBPFCvqWAAyXJ+gwAYr3J+kK+wqQDAQwAAzAAAQwAMXUn34wDcd1gjb5D7d7IAzSrPo0wAIE9yfpCvquY0SQANAbxwgwAwb0G8cK+mGHXPwLrwwwAMQq023QONAbxwkgARL2rPo1gAIW93WCNvmfw20gAAzAAFz1IAAEMAAMkAAFUAB9gyAMQCPwBCOQBCFgKCHAQBMgDBJQFEwEYDhMJDAAEiBUE/2wECAgErAUIV34TA0gFEwQMAAi8AwT8BwR0NgTIAwTsFwTATQi8HwT0BQRgCgToBQQQAAS8FRMHvBUTCLwABFw/EwisCggsLBMRJAAEyB8PdAIFBEgyBBwbBDQsExCEAQgCAA4UABGAYBVhBAAAAO+zCAJjPZXuwj4+UAJDkz2NPoACwT3o9UI+N83VP4CxvyQAcSvZ2z/q674MABPOjAJTNWKNPgvUAlPo9UI+wNQCYuj1Qj7xl4wCU5Xuwj5OUAIHPAAXvTwAF708AAEMAAM8ABe9PAABDAADhAABDAADtAAXvbQAATwAA7QAASQAA+QAAQwAE2wZAQ9sBhUIYB0IGDQIECkInBgIiA8I0AQI+AIE1AIPnAYJCNwECNAEExGcGBMRzAIE86sIoA8PqAYFEwWQIgR4CBMF1AwIqB0TCyQABJARBOwfBJQiBOBDBPQKCOwfCMtqBLwIBEQZBDw0BINqCIQiExMgAxMQ8CUEz3sTExAmDsACDxQAAQbUAjGcRNUYBXHENBI/wKjWDABTeX4LP7TsAvIDBvHCPk2JzD9wRrk9xDQSP2GEBAlxxDQSP7bg1vQEU6ugCz9wsAJiBvHCPmPMBANxBvHCPkqhyiQABzwAF708ABe9PABmvQbxwj6XkAUEPAABMAADqAABDAADqAAXvagACDwAAQwAA4QAAQwAA8AAATwAD9QCKQjIAg+8Ak0TELwCBNQqBEg0D9QCKQicCwTgAgT8BQ8ENwEEhAUEkAITCIAACBgQEw8kEATcAghcEgSECwQUHgTIAhcNrAIEoAsTE2ADBPAFEw7gAg+gGxkTPzQIFrW8AjW+EKnUAia/dOwCNb/siNQCNb/doKQCIr8C+AcBsAcW4dQCNb4H4ewCJr+pBAMmv1ewAhO+SABivcQ0Er9yPAAB7AcDPAAXvTwAASQAAzwAASQAA5AAARgAA8AAARgAA5AAAQwAEgVQBgEMAAPYABe92AABPAAPuC4RCGAFCFgICIQFCOACExEIBgTwNQRUBBISCwABt3UIfA4IoAgEwAUEhBAPTDcZCKgrCN/HEwocAwTQAgxfmxMJmAUTBOQKCAdsBKwKBFAjBLwxDNROBJwrBMAaBKAIBKA1CPA5BIAeBLguCKQxCMQuEw3UAgTkKAy8MQTcBQ/MBR0TLfgCF6zgAjH/LMvMBVcG8UK/AuwCF0q8AjGdbMucBXUG8UK/8IjADAAWI7QFBDAAAVwCAzAAF70wAAEMAAMwAAEkAHH7fdU/SB+3DAADhAABJAADhAABGAADqAABDAATTkQCDGQICEQCCGAVCGQICKQCCIACCBQLCJwbCPgCBJgCBGgZBCwLCEwTCDgLCDwrBHAIBBgTBCgNEwgsCwTgHg/cJSEEXAsEbBUEoAUTDsQIBGwVBDgFDAIAHBARAEMAgD8qIAIlQi0UAjU/x4cABSY/8/wBJj/iFAI2PytFHAgW3CQFBDAAZr0G8UI/y1ACBDwAARgAAzAAAXQHA2wAAQwAA4QAASQAAzwAARgAA2wAAQwAE0jEAA8UAgkI8AEIGA8I8AEICAIP/AEFCMAQCPwBCGQlCPwQDxQCEQRoDQRsBARAExMMIAIE4BAIMA8EmA8TC9QMEwugKgR8NhMMzAQTDaQlDugBDxQAATaAPyT8AUS/0gvU2AFBv8c96tAJceJsy781CbkYAGHziMC/gmcQBEE/6qHKDAC4xDQSP8uE1b8qO88wAAHAAQMwAAEMAAMwAAHAAQMwAAEMAAN4AAEkAAN4AAEYAAj8EAiEBgh8GQ8EBAUI2AEI8AEE1AMEcBIEgCwTCAAPBCAOEwFEAQzMAQSMQBMJYAYIwAEEVA8EzAEEZCcEkBIEhBsTCrgiBLgDEwdsAASy5AwCAA7IAQa8WfEELkXVv6jR8D3FNBK/vwDUv+4L7QwA8QRFLcu/oSPVPQfxQr/OhNW/xuTVGABx6qvKv0ymtAwAcfaIwL/eXbQkAHH3u8C/qIu1DABx5WzLv6wqugwAAzwAgb3FNBK/36DKMAAHPAAXvTAAAQwAA3gAAQwAA5wACDwAAQwAA2wAASQAA7QAARgADyRcHQjoBQQkAQRoWRMALAoIsAgP4AMFCLgFCNAUBMQFBHAdBPwBCFwICHQICHxCCGQOCEwOBFARBPQBBFARBBAGBJgIBBgGCCARBMQfBJgIEwjwBQQoGQT8WwSACAQYLgSYCBMMGA4PGAYZBPBE0rC0sT+KZrS916pzP2oMBgGwAxJxRAgBDAAxfj29BBPzAUitcz9Oo7k/vcuhvUitcz88ABc9PAABTAQxuBrJMABS+vFMPz5UBgFIADHrTslsAHG2J00/coK9DACx16pzP/tVvT+DGKNUAANgAEQ9SK1zJAABDAADhAABbAADnAABbAADYAABDAADYABEPbYnTYQAYj368Uw/ZjcCASQnCGQECEAECEQCCDgXCKAECJQEBHAEBEgdD3xMAQh8BAR0AgRYGQSwPAQQABMHTA0EZDATCgwABEwEBFACEw0YAATsGBMDLAIEJBEERAgTBUQGCGgCCDBXBJQLBCgkBKQECFgTBIw8BDQTCJgIBMQwBKwGDOANBNxRExJ4AARAQgTUDQSsRwTgAwgCAA4UAAawAhavsALjv9uiuT9YAce9SK1zvyKkAlLXqnO/FewIAXwKFsnUAhO/PAAXPTwAYz1IrXO/GIwCZUitc79OG7wCJr/jvAIESABEPQbxQmAAAQwAA3gAAUgAJYJP4AKBv6BVvT/4vsUYAANgAAF4AAMkAEQ9tidNYAABSAADeABPPfrxTPBEHggkCw+wAhEI7AgI6FEIEAkEsAIE2AoEQB4EEAAEOAIEsAITEZgCExH0BgSwAgjIAgSkAgTUAhMFLAAEm2sEkFcIgA0TB/AFEw9cBwT0BAQsFgRoEwSYEASkAhMQUAMXEJQABKQCBPQ1BBQWBKg1BEgFCGAFBHwFD7ACHRMwfAmhPmzLv24Qub0+8lQFQb8pDNQMAPMJuBrJvyl7z7258Uw/607JvyxqtL10J00/MACBPT7yQj9qiMAYAHE+8kI/sLSxDAASRgwFATwAEkYkBQUYAANIACI9dAAFhL8pe889ufFMeAAIVAABDAADVAAXPUgAAQwAA2AAAQwAD4wzEQ+MBwUIqAsPVAUFBEgFEwVIGg+MLgEEjAIEiAkEPAUEdAcTCCQCBPdtEwl8AQi4GAh0AgwkBQSgGBMNrAQE1AUTDpQABHgYBOg1BKwFEw6YCxMKgAATDxAABPAgBAQTBLgLBLQFDuAEDxQAAQaoFfEQQmzLvzouur0I8UK/707Jv85rtL13J02/dSzLv+gu1RgA8QBCbMu/6Ti6PQjxQr93gr0kAPEEEKxzv4M9vb98bM+9EKxzvxcayQwANLzxTEgAwT13J02/U6O5v/YIxyQANba0sTwAcbO6wL9IjLVgAANsAAhgABQ9VABxK3fPPbzxTGwAMSt3zxgAMW+IwEgANAjxQlQAARgAcbO6wL/3lrVIAAN4AAEYAAMwAAEYAA+oFQUI6AQITBgInBUIsBIIgAII7AcIRAwEgAIEnAQEjDMMMAoEvBIIPAUEdDMTBsACBEgKCFgYCFAMBAwFBOAuBDw7Ew6wAhMOUBMTBAgAExAYAATMBBME1AQEVAoEhB0EdAoIfBgTDjAFBDwQCAhKBGQ+BON5BBg+EwvIAgSwAgT0ExMLYAoTErAFExIoAARcBQS8EgwCAA7oAjOAP0LUACICf3hjggAAgLIbIN6/PAAlgLIYAPEPIL88ku/hv/YMPT4AAICywtjXv96AtD0AAICy9pfRDABiBvHCPsE7xGZxRQimPtT+30gAsZxC1T2atOG/Z5hKPADxEGwn37+woiI+GVeNPkbt3r8OKTA+yjmNPhsg3r9/mTIkAPIjwTvav3PCGD5FCKY+GbTbvyO2GT4G8cI+Zc3Vv1KntT0G8cI+PZHcvwAAAABEsac+mB1sALG4MTs+TPDbvyhJDDAAIlzozABxoB9OPmDE3ZAAsWN2jD702Nu/bYURJABxGbTbv/dc/VQAEnj5AAGcCghgCg/gAgUIeBUTEDwABFuAD+OLDQgsEQgcAwj8Cg8QAwkEBAgEeAUECAUTA5gCBOACBNAMBCwgBHAYDHgFCPg9ExFEAwRUPRMFCAAPwAoJCEAIEwekAhMJRBEEiD4ETA0TC6QABIg2BFxBCDgtExIkAATMFRMJtBUE2AUEXEcTCrwABKANBNgFEw60ABMPSAYTFXwIBKgBCAIADhQABhwDA7wCU74AAICyBAMBDAADsAIBDAADsAJEvkUIptQCSb7KOY0EAwhMAwUMAAYQA1O+GVeNPlgDF71YAxS9pAJ0I7YZvgbxwrwCAQwAA+wCAQwACAQDCMQDCCgDCAQDCBwDCLgDA2QDBXgAMfdc/QwACBwDCLQFCBwDCHwID9wNEQTgAg9wCAUTBEACBBQWEwVYAARMCAQ8IwQEAwRYCATwCgQwIwTMDwTkBRMN+AQEsAoTBWgACOACCCBBCBADExAcAwT4HRcFmAIEJC4TByQAEwe0CAQ8FAjcZAjcDRMSgAAEzAUIIAYTCmAACKgeExTcCBMU5AITCggADAQDBHgDBGAuEw9MABMNMAAEAA4EV3cOCAMPFAABBgwJBhwD8gwAAEXt3r9jXyy+yjmNvvoR2r9Obhe+9rupvhrYBVa+AAAAAEAD8gwAAGwn378Z3h6+/FuNvhi027/p4Bi+B/HCvvJQBmK9B/HCvr9oBhG9B50FpAYGDABEiEX7vGgGYp5C1b2ZmuQFYhQqkL52ZyAGsfRkq75L8Nu/xmkLYAATWxQGsaEfTr5izdW/JbW4bAAi+hG8BgS0AAQgBHEYtNu/XKj7JAATbBUADBAXCNAICNgFCCAGCBwDCOQFEwVUABMFeAYP9AgFEwJMAhMHBAMTB3gACPQYBJQIBJAbBBADD/wFDQj4AgRACQQwCwTUAgQQDgQQHhMGTAIItHQTB+gIBGgeBDwOExEYAAT0DRMHHAEEuA4E0A0ECAYEQA4EzAUTCVgRCOQeBEQGBNwCBHATExNsEQjIHgwCAA7oAgbUAgg4AggUAghcAgO8AkQ+/FuNXAJBPgfxwsgCdFyo+z0H8cJcAgEMAAPUAgEMABUaYAkoAACMAgMEAwFIAAjUAgM0AyY+AHADAQwAA3ADFz5wAxQ+vAICSAkjAABAAwEPlg9AAwUI1AIPvAIFCNQLCKwICNQCD/AFEQjsAghgCQhQBgQUBghgDhcJ7AIE3AIE6AgTCxwABOQFBIQTCJwTEw4kAAQkDgSQHhMHCAYEqAUTBGQDBGg9BEQhEwdECATcCQRsCxMHVAgEoCEEpAsEwBMTDdgFEw3AAgQACQQnjwSsQg+oHgETEsgCBIghBBAPBAQRDAIAD9QCARMz4ABin0TVv3Y7aBpitbPbvzW/UAvyD8Ko1r8APu09eX4LP2OE1b8CNM89xDQSP+Cgyr8yanQaYnDw27/kSlALMZuY0RgA5Qbxwj644Na/jDbSPaugPAABUBoDPAABDAADPAABoAgDPAABTAgDPAABdCQDhADBvXl+Cz/sRdW/w7DpPAADtAABDAADtAABSAATWvkAD4QFFQicHg+sCAUIkAUEgAIEbAgEvBoIhA4IeC0IEEIIoBwEQAAETAIPsAsBEwyYAgQwNgTABQjYSQSQBQTMBxMFTAIEIAMEyAsEZAgTDjgLBJwTBGAOBCgFBJwFEwpgAgRAAA9oAikESA7xBwXZ279fqhA+BvHCvrWz27+l5Rg+d/PAI0G/YW0LDAADJADxBb4G8cK+VpjRv29vtD1388K+26DKDACxxTQSvz8B1L95Ee1AG3FzRNW/UObwDADzCaCo1r8nu/Q9en4Lv5fg1r+lnNk9HaMLv2AANb5383gAAQwAA2AAF71gALK9xTQSv8BF1b9iXFQAYjmE1b915rgbA1QARL0dowtsAES9en4LhAABPAADnAABDABxvfrTv9Ly7AwAA0gAAQwACCwLCBgFCDQRCDQICJATD4wCAQ8QEQkIKBYP5BgBBGQHBGwsCNAmCCQODEgFDywLAQQ8DhMNdA0TBQgAD1hMBRMVCAsTFUAFBEwICHAIDCwLBGQWBFQFBCQFBHgsBAgZEw/EChMJCAAIIAsIFCQTCygRBHwIBHAWExMYAAQkVhMLzAAEcBEEtAUEBE4E4CkTFbwIDnAFDxQAATOAPzaEBTH3CqsENXHENJK/phueHDXxBMQ0kr+DMau/2vfBPcQ0kr8KmbYkAHHSq4S/kju9DAA0gK5zMACBvcQ0kr/Ks7E8AHGArnO/EFirDABxxDSSvz7ItgwAcQPOhL8EgL0MAEOArnO/eAAIPABEvYCuc2AAAQwAA0gAASQAA0gAF71IAAEkAAOoAAEkAAOoAGe90quEv2CQBQjgBwjsAgQsAQR8BATDnAj4BwgoAwgcAw8QAwUPkAUFBHgFCCALBAQDBDQIBEwvBEQFBHgFCAOJCJhYD5AFAQRwCASQBRMK5AoTDZATD8gCEQTUBQiwAhMQ4AUEHBEE2AoE+BsPREUBBGABCAIADhQABrgbIZI7RB5xPYGuc78EgPwdgT1IrXO/Psi2fCbxBAPOhL8KmbY/w37PPTarhL/3CqsMABIovAIBJAASKIwCAQwAsUitc7/2U70/+L7FABwDVAA1vYGuVAABUAIxEFirMAASKPgCSD/a98FUABe9VAABSAADqAABDAADkAA1vTarSAABMAADnAABDAADVAABDAATZg0BDygICQhcAgi8AgicCgQQCAQsAgSMEBMCsA0EeDkEwE4MxBsPeAUFCLwQBEQZBOgKBLgND8gQAQQACxMKZBMTBAgAD/PNBRMMgAQTDIwFBLACDAg4D7ACEQSYEASkAgSMAggMJw/cRwETEgAGBNwbDpwCDxQAAQZILAMIAgF8IAMIAlM9NquEP2gCUz2BrnM/gAIBJAAHmAIXP7ACEz8sAlc9KDSSP+wCEz84AgEYAAekAgRgAAEMIQMwAES9A86EYAABGAADYAAXvTwAAQwAA7QAF72cAAEwAAPAAHW9NquEP4ihNB8EnAABPAADkAABDAAPSCwRD2wFBQiAEA9kCAUP+AIRCOwCCGQICLglBJgQBFQIBPAKCKQjFwqMAgiEEwhYCAhMCAiUFgg0CBMJzAITCWANBMATBEghBCwyBNQCBPwKBNQQEwpgBRMQBAgTERAAEwu8BRMRhAUTEhgACAg9Ew0UAARgEARwVASwBQTAGQTsAgSoFg+YGRkENAgiRgs0CGIoNJI/mFfsB1MoNJI/pUAIYig0kj9UPCgIVkitcz+iQAgEMAABRAIWDhwIBDwAARgAIkS0TAixSK1zPz8VtL+fAbpAAyKRgUAIQ0itcz+EAAEwAANIAAEEAwNsAES90quEhAAB4AIDSAABDAADYAABDAADVAABDAAPNAgFCFwQDxwINQgkHAgcCAgICw8kHAUTA6ANBLgCBEAIEwgYAAToDxMDhAUTDxgABHhBBAQfCJAhBEwAFwpsEASEDQQoJATINBMKPAATBggABLAqBKgCBOACEw98CAT0DQQIJBMOyAIEPAgEGDgPRBAZBIwCIfJWgAJTvXs1kj8MAHE9ezWSPy8wwAoBGADxAF2Yn7/Dfs+9epqfPw3Cn9A/JQnEDABEPQnEnyQARD16mp88AAFIACFsCewCAUgAMXgnjkgAcch+rj94J45IACUpzAwAFD0MAHTDfs89yH6uPAABSAAhmRpcCwVIAHSKZrS9uJChSABEPbiQoSQAATAACIwCCHQCCPgoCMgeCFAQCDATD8AKEQhsBQRYCBMFCAITAQgABEgFBGQCBOgqBBwIBPwYBD+ZEwRUBQQ0CAzsFQRMAgQYKwTIFQR0AgTACATgCA9wDQkE/B4EAAgEmBUMjBUTDBADBDg3BDATBBwIExBoBQR0EA8QCBUTMOwABBQCQyvMrr8MABQ9DACTw37Pvcp+rr9ejAJTfJqfvw6MAjEKxJ8wAHTDfs89yn6uGABEPQrEnzAAMj18miQAoopmtL26kKG/swiYAlN9NZK/9AQDMX01kkgAR4pmtD0kABc9JAABDAASVqgFF70MAAEYABdUnAoIFAIIAAUPXAIdD7QKAQQQBwQwIQQABQQQDQScCgToBA9cAgkIsAcTBoAHBGg5EwVoBARsAhMNkAQEABgE4BIEgAcEzA8EzCMEtBITCRgCCOgXEwzQEgSwAgRUJgTwAgScBw9EAhUE0ASSeCeOP4pmtL3eRAIBmAxx3syuv1jCnxgAcV7En7+pmJ88KxLPFAIBDAAhxH50AoQ/w37PPcR+riQARD3Pmp88AHE9XsSfvzhW7AwBMA9Edi+rPzwPIbQITA0BGAAEhAA0YpChDABEPWKQoSQAARQQAzwAAQwAA1QAAQwAMe8anqgABwwAARgAF2BcAgjQBA+gBBEIgAIIMAoIpAIPuAQNBCwXEwIoCQhcBwRoAgSAAgRQBwQ0CgQcBwSgFwTYOwT8AQQgBwgkJhMOOAUEuAQEMCYE0AQEjAcEmCYIlBcIhB0InB0ENCEEkCAEbA0ETBIE0AQP0D4tBIwCB8wBEz8IAlO9YpChPxgAUz3ENJI/FAIIJAAiPWLYBgSYAgQkAAEwAAM4AgEwAAfIAgFgAAO8AgEMAAMEAwQwAAE8AAMwAFM9z5qfP3QCAUgABxwDBDwARD3ezK4kAAE8AAMkAFg9XsSfP4wCCGwPCIwCCLgECIACBNADDzQSCQgoEgSYAhMDnAQESB0IlBcTD7QPBGAEBKR/BDwmBAAaCFQdBIAHDLBZEwV8DATICRMJBAUEyDgEWCYEcAIIoBcEjAIEYAIE5CoTCgAFCBASEw+kDARUBwTwBASkDAR0Gg8oEgUESAEIAgAOFAAGAB0DgAI1PW6SlAQUvQwAdMN+zz3vgK7sTUE9yarCDABxNtbDPZq0vQwAcYpmtD0CI7fQBETDfs+9MABxima0vQIjtyQARDbWw70wAHHDfs+9yarCMACxit29PRuzrr8HzYSQBXGyyLa/7KmEbAUxCZm2PAB0ima0PTDwwhgARL0JmbYwAES9ssi2SAAyvRuzqABjima0vTDwYABSZrQ93s3ABQH4AjjNrr8AHQiMAgQkAQToIRMA8B4IVA8IeA8I1AIImAII+AIISAUInAUEvAIEtAQEZBIIYA8TBvgfBPgGFwIYAgRQQQRgBQToCxMDOAwIPAoEWAoTCKQHBOwCEwW8DAToAhMD0AIELGcEnAcIMEQEbAUEGAoEEBIEY7cEMAUEHA8EMAUMZBcPlBcBBLgFBJwPBLwiBLQiDAIABLABBgIADtQCId7NRAwBOAcFDAACdAIXP3QCAtwEN929vRgAFL0YAAMEAwH4UgOMAhc/pAIBPAAD+AIEJAAXvSQAFL0kAANkAwEkAANMAwE8AANwAwQYAEG9yarCDAADWAMBDAADcAMEDAAUvQwAA2QDGD/UAgiAAgiwHwjIDAjsBwgEAw/UAgUIyAIEvAIEOAIEqCIEjAITB6wkBLAMBGgCBMAtBGAFBIwfBJQ1D2xVARMJ7AcEEAgEvAwEzAIEZAUEeAoTEeQCBCQFBJgoExMYABMTzBkTBwgACEgPBJwFBLQKBPwUBEQgDJgFCJAFBDwaBCwjEww8BAT4DASAMwRkLA8cEhkEbB0DuE4iPQBUBQEkDwQMAHU21sM9mbS9pAzHapKhv/rvYb821sO9GAAUvRgAA4ACATAAYcN+zz3tgDwFAYQPA5wFAQwABBgAYVe+vT3H2IQFAaQaEgeEBQF0GhKxhAViv4rdvT0ZhAVXv1e+vb0wADW9B5kkACK9GfAFAcAAIbHI5AUBSAADtAUBDAAi282QAAfMBQEwADnbza5sHQjsAghADQjsAggIcA/MBQUPBANBCJAiExNsBRMTUBwTAwgAExAYAARQBQQgCwg0AwgoAxMI7AgECBUTBmwDBIgNBIQIBJQuBEASBEADBIgLEw/MCAR0BQQ0IASr4QSEBQTYBQQEPRMMZAAE4AIE+AITEkwdEwwIAAgcAxMVWAYTFRQDBLgLBDwGExE0AAh4HQ7cBQ8UAAEG8AUEHAMhBvE8BQEsAgQMAITDfs89navCP7wCQ46Ztj+AAjU9OckMAES9Ocm2JABFvY6ZthxSIp2rVAB1NtbDPXe0vVgSIpSRZBJhw37PPWqAaAYBBAMjl7IMAEJmtD1agAYBkAAFDAA03b29JABSw37PvWo4BgGsAwdgAEG9lJGhhAB0ima0PbQitwwAOr20IvAFCFgIBDgBD8QICQgoAw/wBQUIWAMP/AUFCJAdCMQSEwm4CARcEAj4GgQUBg/EEgUTDPARBLACEwS0IggwGAgYGAxUOQSgCASYKASICAS4JQT0DQRsLhMJMAkEIAwIEAMTDnwABIAQCJgQDAATEwlQBgjUMQSEBhMR+AIMAgAkZgCTogJiGbQotS/9IKCNAgCEAg8K/TgMFwRg+NoFwHzt6b/W/3G/9aEFQHQCnj/CwHs/98kFABOogK1n/Q2gUFDVA2BemGnLAQub/y0tO9BD3lZg4WHORCQyCMPN7HsADwIAACSzCI4AAcwB9AXaNNo7AAAAAKXUxLu4Y667xqreODYAxMOUSTk60GY2+KCXOXECCAIADhQABuFT9Dkod8E9AAAAsybopLzOTEE+AAAAs365pDtxeRM+oGyfPoIflj0H3+w98FUbPnhGJrztU9A9yIW0PE74u7zsnUg+yIW0PP7dpL08AHFsxJm9mwdSSADxELCOLTu6gW8+3D1NPkMtjzw400Q+mo0DPjsrTb0ispEkAPEEgpSqvMq9iz6nKtc9eEYmvPRdeBgAT6POUL3hUxEPGQMFCEEGCF0JCDEMCKkDBEUJAW0BAzEDBJ0FEwIBExMDGAAEUQkESQME0QsTCQ0GBAEPBDUkEwt4AARRCQQJHhMMTQkEcQkTCwUGBM0CBHFHEwvNFQwCAA/YAQnxACKykb4AAACzgpSqvJsHUgwAhLCOLTtxeRO+2AFEuoFvvpwBRMq9i76EAUTsnUi+2AEx9F14PABxo85Qvc5MQQwAhH65pDsH3+y9FAJEONNEvtgBRCh3wb1QAkTtU9C9LAIEPAA/bMSZ2AGiBCEFBOQBBLQBBAEIBFFDBIUzEwoMAgRhIgShFQR1CwRFDg7EAQ8UAAEGSSrT/+OSvsiIq7zqBLy8fOQBYo2Nqry8X6gBYrHJUL2ORqgB8g9uxJm910UmvoMKpr1NwWG9lfV+vr761r0oR4K7egoUAmL9mS87Fnq0AfQlVPCkvMLVYr1KUfS9WTigu6AHw730ej2+SsZ9vG9NEL6B6F2+rjsIPQAAAACibJ++/t2kPWwAMfympKAE8x4aJYW+bbBfPcTV4rxvMUK+mOisPIjQt7zUMoy+S61FPRazN72OQJO+etV1PVrSAg8hIiEEsAMMvRkIbRwImScTA3kSBMQDBHUPBLwDBOwDBPEJD/ABBQjYARMLgAAE7QkI4RkEAQ0TDgwABGkXBLEXBBkKBCkcEwh5EgRdJwztBggRBwSdCgRxJw8dFQETDxkKBIleD2gCHQjkAQFUrwPYAUeI0Lc8zAEUPcwBRG9NED4gAkeV9X4+aAIB0AVi/ZkvO45GYAZi/KakOxZ6eAaEVPCkvMTV4jwsAkSgB8M9dAJE10UmPrwCR//jkj74AgFUAESNjaq8VACEbsSZvcLVYj28AiK8X0gGT7HJUL1oAikISAYIMAYItQkEjAIEYQkTAfAFEwJ0AgRcAgQwBhMDBAAMbRcTBVACBBwEBEwECDAGDDUkBIEPExBMBgThDgQlEhMIGAAIoQ8E8QsEBRoEdAIE2TcEnSEEaQ8E1U0E9R4EKUAExR4EGRUEsR0IAgAfZ1UJAhyVVQn8CaOXMb9sCRm/zK9ev2zsKj8PryM/fAoYv1UJ+A2AWmgLWw4LO5dbsuxcD3lzHSw80pkWQYFIbM0OdwBzAAAAAJN2AdAJ/x0HAAAAApP81z5LxyC6uDmxPoIWKb3XfQA+wKcruQCs9biIhqQ+2xakvB20umOsFiImASYE4kLlnr8AAIC09JyqvXf8DADxEDFzr732KKK/gIXGPCk8c70/xqC/P2ORPIl7Vr0ABJ8wAGIp74i9jHwMAPI/lV3Hvdnqn78AXNE6E3HOvSjfo7+UFtU8yUaEvaClpb8dQDE9vrDlu08spL/kBCk9XaeAu1vsn79kv/Y7JN02va3xor/ijw89DKaeODgeVABimGVove66DABiDR3PvYnRDADyk23Y0b0SvaG/MMv6Oo3R371TpaW/kMa6PJumib3gJae/cCUnPaDKDrxGF6i/3jVMPUv/Dj3AyKa/Ze1UPZ//FD2nf6W/lm9NPWaRHz1AJqK/MHvRPGx+jTvpbqS/ed42PfEALT3pvqO/x70UPcpVOz21SaW/AyQ0PSdvvD1dFKW/mckQPXVBvz2vSqC/AACAtLjy0rypYqG/AACAtDqF4b2GnAwAcnzC471SjaIsAWGJ473l56MMAPKH7LLevQ03p7/HNnc8Ke+IveRyqL/EKQw9yt0PvPw3qb9lmjQ9tnUOPVsFqb+022Q9ihavPZPrp78ANmw9DaSxPUzTpr9IjWU9Zwu1Pbnmpb8l2lE98dm4PWG5pr+clFQ9fMXlPe0ppr9cMTs9fMXlPeompr/wmDk9fMXlPV3wpb/ktxw9fMXlPW9Ppb8uo9o8q+nAPV//tABxTzC0O4Q9pqgAcUbEvr00HqgMAPKHVMmPvSpXqL8U/YQ7ZDeCvVhaqb+Uycg8nJLtu5f+qb9JvBE94GITPdr1qb9uoFA9DMqtPVg2qr/+ClU9fMXlPaUKqr9iplg9fMXlPVFqqb8m4GU9fMXlPeSeqL8Dx2o9fMXlPTh5qL/crWs9fMXlPTeHp78Jn2U9fMXlPXYbpr/z4vs8fMXlPd/xpb9G9508dS7BPWOGXAFiJOxAPMGAqADxBKLofL2Tuam/SgdXPHEejLv1ManAAPI/uP0VvfJMqr+S8dE8WQ8dPZeYqr+rhTI91w6uPVy9qr9Cyzs9fMXlPcqlpr8BGMg8fMXlPaDDpr+oVMM8fMXlPZLjpr8KRGo8b+2/Pb/cyAHyA7dK0zxywKW/qI0WO89LVj0AUWwA8mMk2rS8eNWqv2sfDz0Nt689uuKqv+rcIz18xeU9Jninv7m0pjx8xeU9Kv+nvy7DTDzsX709dg2nv4A+Nzl7S1A9+JKnv3GkpTx8xeU9rG6ov1kWnTx8xeU9eYSlvwAAgLTxAC098QinvwAAgLTrKE09C3B4APEIAGeLu++hqr+wodc8W4myPXjrqr+w6x14APIX8hipv3LcZzyS+Lk9+WCpv7hIqzx8xeU9qFWovxDWATuj0EU9H8pUAGJXEC89tmlUAPEIh8Asu9MFqr8Jv5s8kR62PXG5qr8zBgBUAHFHwaq/MpoEDABiMWWpv0v6VABxHC+qv71RzWAA4rNmqb8Y+fM7F2E4PdlbVABiAMAAOmnPsAFiO6ecPBgcDABichMiPcU7pAFxfMXlPUACAAEAEwHSDBMACAAPGxkFCCYNEhovAGMAGgAAACsMAFMrAAAAOgwAUzoAAABEDABTRAAAAE4MAFNOAAAATwwAU08AAABWDABTVgAAAGAMAFNgAAAAXwwAU18AAABeDABTXgAAAFcMAFNXAAAAUAwAU1AAAABGDABTRgAAAD0MAEE9AAAAcwoDCAARLQoAAggAEywMAFMsAAAAHgwAEx4+uhMACAASHAsAYwAcAAAAGwwAExuGCQRXTQTSBgR2BxMAogcE8gcMfgoEm0UELggTAggAEwh8AQgKCBMJBggIgxEEfgoICzIEJggISgwEExoE/gcPgx8JBA8gDzs3EQgHPRMTjg4EQxEE/z8I+rwE2g4TCz8VEwoIAASXFFMUAAAAFooKFxYcAFMVAAAAF4cUUxcAAAAYDAATGFa0EwwIABMakAEEevUTD6wBExwMABMczAETDwgABJsaBILLExAAAhMfQg8TH18SFxHGwRMRGAAEEAATIGK8ExIIABMiDAATIrrNExIIABMTBAATIy8VExQYABMkEAATJPwAExUIABMXCABTJAAAACUMABMlCAETFxQAExgMAQyW1xMnGAATJxgBBHbsEygQAFMoAAAAKQwAEyk+0hMZCAATGsgDEyrMAxMeGAMEiuYTLDQDEx8IABMuEAETLiQBUyAAAAAvDAETIBgABBAAUy8AAAAwHABTMAAAADEMABMxMAETIhQAEzIQAFMyAAAAMwwAUzMAAAA0DAATNDwBEyMUABM1EABTNQAAADYMABM2AtITJBQAEzcQABM3PAETJQwAEyYEABM3KAATJggAEzUYABM1ZAATJggAEzMYABMzoAATJggAE0AYAFNAAAAASAwAU0gAAABSDABTUgAAAFoMAFNaAAAAWQwAU1kAAABhDABTYQAAAFwMAFNcAAAAWwwAU1sAAABUDABTVAAAAE0MAFNNAAAATAwAU0wAAABJDABTSQAAAEIMAFNCAAAAQQwAU0EAAAA4DAATOAQCEyYIABMoGAATKDgCEyksABMqGAJTOAAAADkMABM5HAITKxQAEzoMAhM78AETLmQFEy8MAhM8+AETLxgAEz0YABc9HABTPgAAAD8oABM/CAITMCAAEz4QABM/bAETMiwAE0CkABNBiAATOewAE0IQAFNCAAAAQwwAE0OQBhM6FAATRRAAE0WcBhM8LAYTRnQAE0Z4AFM+AAAAR3AAEz5cBgQQABNHhAATQCQAE0h4ARNJZACTQwAAAEoAAABLEAATS3AAE0OsARNMGAATTNQBE0MIABNKlAATRSwHE0VEABNPQAATTxgAE0b4BhNHgAATUXACE0cIABNIGAATUBwAU0oAAABTTAATSmwAE1SkABdUHAATVZgHE0sUAAQQABNVpAcTUHwHE1iAABNYYAATUQwAE1kQABNZ9AITUQgAE1JQABNYTAATU9gCE1sYABNbAAMTUwgABCgAE134BxNVCAATX0AAE18oCBNVCAATVhgAE1g0ABNXMAATWJgAE14YABNYYAATYRgAE2GQAw/2EBUTGswN8QQP7Ko/sOsdPYDF5T3yvao/Qss7DABxB7qqPzMGAAwA8RDqoao/sKHXPF6Jsj0n1ao/ax8PPRC3rz2eNqo//gpVJADym9+Yqj+rhTI92g6uPWIvqj+9Uc08gMXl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ZQESAAAARGVlcHdva2VuIC0gR3JlbW9yFgB7Q2VsdG9yFSwAq1Zlc3BlcmlhbhEZAD5DYW5EAE5FdHJlKwBrQWRyZXQUQACbR2FueW1lZGUTGACLRmVsaW5vchAXAExLaGFunACPTGlnaHRib3KcAAA8cHJhLgCcQ2VsZXN0aWFsWwBMSGl2ZZ4AjFJlZ2luYWxk9gBcVGlyYW4tAJtEcmFra2FyZBm0AEVOdXR0QAEMHQBFQXJjaB0ADKwAQVN1ZG/FAAxrAIxIZWxpb2Rhck4A61lhbmdLYW5pbmNoZW4YiAA1WWluHAAMOQBFVm9pZB0ADBMCe0ZvZGRlchZPAKxDcnlzdGFsaXRovAF8RXBvcmlvbhcAfFR1cnRvdXKXAMxBYnlzc0R3ZWxsZXJ6AGxMdXhhcml+AVxFbHl0aCwBnE1hdWxyYWl0aCwBQE1pcmUeAgyPAPgdQXVyb3JhbgcAAABTdHJpcGVzDQAAAEdhbWUgLSBTaGl6aGkGAAAAQ3Jvd24bAOhFbmthcmkFAAAATWFzaxoAYFZlcmRhbhoAXFJhY2VzogCcVGVzdEhhbmRzAgFQZGVhZGEdA0tpYW4aZgHsZXBpY2d1YXJkbW9kZWy3AetUYWRwb2xlU3RhZ2UyDzsAHnAgAgErA4xuaW5nSGVybxEBMEljZRcAGyJHAPsIRWFnZXIgVHJhZGVzbWFuIChNYWxlKSQmAPMCVGF0dGVyZWQgSW5pdGlhdGUoABshKADjTWVyY2hhbnQgUm9iZXMlAAxzACBIaUoAACsAX2VuYXJ5JgAEbFdoYWxlcnEAGyZxAPMEUGF0aGZpbmRlciBTb3JjZXJlclAAGyUqADBSZWTnACB2ZVYAU0Nsb2FrKQAbKCkAb1B1cnBsZSwAAxsnLABPV2hpdCsABBsmKwBPR3JleVUAAwwqAD9CbHVUAAQbG1QAg1N0cmFuZGVkygAMaQHVU2tlcHRpYyBQaW9uZRkBGyBFAMRDZXJ1bGVhbiBHb3cAAgzoACBJZ/gBIG9uwQBlaWxibGF6TwAMvgD0A1NlYW1zdHJlc3MncyBBdHRpci0CGyp5APMIVHJvdWJsZW1ha2VyJ3MgT3ZlcmNvYXTNABsjLgAwTWFy2AWTIEFydGlzdCBGJwANggIKJwACzwIbHUwAAA0GVCBEcm9umwAMLQL2AFZldGVyYW4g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",
	Races = {
		"Original",
		"Deepwoken - AbyssDweller",
		"Deepwoken - Adret",
		"Deepwoken - ArchVesperian",
		"Deepwoken - Auroran",
		"Deepwoken - Canor",
		"Deepwoken - Capra",
		"Deepwoken - Celestial",
		"Deepwoken - Celtor",
		"Deepwoken - Crystalith",
		"Deepwoken - Drakkard",
		"Deepwoken - Elyth",
		"Deepwoken - Eporion",
		"Deepwoken - Etrean",
		"Deepwoken - Felinor",
		"Deepwoken - Fodder",
		"Deepwoken - Ganymede",
		"Deepwoken - Gremor",
		"Deepwoken - Heliodar",
		"Deepwoken - Hive",
		"Deepwoken - Khan",
		"Deepwoken - Lightborn",
		"Deepwoken - Luxari",
		"Deepwoken - Maulraith",
		"Deepwoken - Mireborn",
		"Deepwoken - NuttVesperian",
		"Deepwoken - Reginald",
		"Deepwoken - SudoCapra",
		"Deepwoken - Tiran",
		"Deepwoken - Turtour",
		"Deepwoken - Vesperian",
		"Deepwoken - VoidKaninchen",
		"Deepwoken - YangKaninchen",
		"Deepwoken - YinKaninchen",
		"Game - Auren",
		"Game - Elorin",
		"Game - Enkari",
		"Game - Iwaru",
		"Game - Kokori",
		"Game - Mazari",
		"Game - Navari",
		"Game - Noctari",
		"Game - Onari",
		"Game - Scalen",
		"Game - Shizhi",
		"Game - Verdan",
		"Game - Zora",
	},
	Outfits = {
		"Original",
		"Deepwoken - 11th Legion Plate (Male)",
		"Deepwoken - AuroranGremor (Male)",
		"Deepwoken - Authority Commander (Male)",
		"Deepwoken - Authority Commander Uniform (Male)",
		"Deepwoken - Authority Peacekeeper Armour (Male)",
		"Deepwoken - Big Hoss (Male)",
		"Deepwoken - Black Diver (Male)",
		"Deepwoken - Blue Adventurer's Garb (Male)",
		"Deepwoken - Blue Commoner's Garb (Male)",
		"Deepwoken - Blue Traveler Cloak (Male)",
		"Deepwoken - Bounty Hunter (Male)",
		"Deepwoken - CC (Male)",
		"Deepwoken - Celtorian Tideknight (Male)",
		"Deepwoken - Cerulean Gown (Male)",
		"Deepwoken - Cirno (Male)",
		"Deepwoken - Cloak of Winds (Male)",
		"Deepwoken - Collector (Male)",
		"Deepwoken - Cutthroat Light Armor (Male)",
		"Deepwoken - Darksteel Plate (Male)",
		"Deepwoken - Der Freischutz's Coat (Male)",
		"Deepwoken - Diver Apprentice Robes (Male)",
		"Deepwoken - Duelist's Attire (Male)",
		"Deepwoken - Eager Tradesman (Male)",
		"Deepwoken - Etrean Guard (Male)",
		"Deepwoken - Experienced Adventurer (Male)",
		"Deepwoken - Familiar Heretic's Armor (Male)",
		"Deepwoken - Familiar Knight's Armor (Male)",
		"Deepwoken - Ferryman's Coat (Male)",
		"Deepwoken - Flame Worshipper Armor (Male)",
		"Deepwoken - Gilgamesh (Male)",
		"Deepwoken - Gilgamesh Armor (Male)",
		"Deepwoken - Grand Pathfinder Cloak (Male)",
		"Deepwoken - Green Adventurer's Garb (Male)",
		"Deepwoken - Green Commoner's Garb (Male)",
		"Deepwoken - Grey Adventurer's Garb (Male)",
		"Deepwoken - Grey Traveler Cloak (Male)",
		"Deepwoken - Heretic's Memento (Male)",
		"Deepwoken - Hired Mercenary (Male)",
		"Deepwoken - Hive Adjudicator (Male)",
		"Deepwoken - Hive Drone (Male)",
		"Deepwoken - Hive Leader's Garment (Male)",
		"Deepwoken - Hive Tactician Armor (Male)",
		"Deepwoken - IceHero",
		"Deepwoken - Icebringer's Vestments (Male)",
		"Deepwoken - Ignition Deepdelver (Male)",
		"Deepwoken - Ignition Trailblazer (Male)",
		"Deepwoken - Ignition Union Uniform (Male)",
		"Deepwoken - Jade Vigil's Weave (Male)",
		"Deepwoken - Jester's Garb (Male)",
		"Deepwoken - Justicar's Armor (Male)",
		"Deepwoken - Kaido (Male)",
		"Deepwoken - Kanoh Agito (Male)",
		"Deepwoken - Keeper (Male)",
		"Deepwoken - KnightArmor (Male)",
		"Deepwoken - Legion Centurion (Male)",
		"Deepwoken - Legion Master (Male)",
		"Deepwoken - LightningHero",
		"Deepwoken - Martial Artist (Male)",
		"Deepwoken - Martial Artist F (Male)",
		"Deepwoken - Merchant Robes (Male)",
		"Deepwoken - Mod Business Casual (Male)",
		"Deepwoken - Mod Business Competitive (Male)",
		"Deepwoken - Mod Skirt (Male)",
		"Deepwoken - Mod Suit (Male)",
		"Deepwoken - Moonseye (Male)",
		"Deepwoken - Mr Toon (Male)",
		"Deepwoken - Navaen Nomad Robes (Male)",
		"Deepwoken - Navaen War Chief (Male)",
		"Deepwoken - Pathfinder Arch-Sorcerer (Male)",
		"Deepwoken - Pathfinder Cloak (Male)",
		"Deepwoken - Pathfinder Sorcerer (Male)",
		"Deepwoken - Pathfinder Thaumaturge (Male)",
		"Deepwoken - Prophet's Cloak (Male)",
		"Deepwoken - Prototype Black Diver (Male)",
		"Deepwoken - Purple Adventurer's Garb (Male)",
		"Deepwoken - Purple Commoner's Garb (Male)",
		"Deepwoken - Purple Traveler Cloak (Male)",
		"Deepwoken - Red Adventurer's Garb (Male)",
		"Deepwoken - Red Commoner's Garb (Male)",
		"Deepwoken - Red Traveler Cloak (Male)",
		"Deepwoken - Royal Etrean Guard (Male)",
		"Deepwoken - Sanguine Finery (Male)",
		"Deepwoken - Scholar (Male)",
		"Deepwoken - SeaAdventurer (Male)",
		"Deepwoken - Seamstress's Attire (Male)",
		"Deepwoken - Shadow Hunter (Male)",
		"Deepwoken - Shimmer (Male)",
		"Deepwoken - Skeptic Pioneer (Male)",
		"Deepwoken - Soren (Male)",
		"Deepwoken - Steel Plate (Male)",
		"Deepwoken - Stormchanter's Raiments (Male)",
		"Deepwoken - Stranded (Male)",
		"Deepwoken - Summer Company Uniform (Male)",
		"Deepwoken - Summer Dragoon (Male)",
		"Deepwoken - TadpoleStage2",
		"Deepwoken - Tattered Initiate (Male)",
		"Deepwoken - Tempestmaker's Threads (Male)",
		"Deepwoken - TestHands",
		"Deepwoken - Trickster's Habit (Male)",
		"Deepwoken - Troublemaker's Overcoat (Male)",
		"Deepwoken - Unsung (Male)",
		"Deepwoken - Verdant Sniper (Male)",
		"Deepwoken - Veteran Adventurer (Male)",
		"Deepwoken - Vigil Initiate (Male)",
		"Deepwoken - Vigil Sentinel (Male)",
		"Deepwoken - Whaler Coat (Male)",
		"Deepwoken - Whaler Initiate (Male)",
		"Deepwoken - White Adventurer's Garb (Male)",
		"Deepwoken - White Mod Suit (Male)",
		"Deepwoken - White Traveler Cloak (Male)",
		"Deepwoken - Windrunner Robes (Male)",
		"Deepwoken - WinterWarriorBlue (Male)",
		"Deepwoken - WinterWarriorGreen (Male)",
		"Deepwoken - WinterWarriorRed (Male)",
		"Deepwoken - Wishmaker (Male)",
		"Deepwoken - Wyvern (Male)",
		"Deepwoken - Wyvern Leader (Male)",
		"Deepwoken - Wyvern Officer (Male)",
		"Deepwoken - deadadretian",
		"Deepwoken - epicguardmodel",
		"Deepwoken - par",
		"Game - Akagane",
		"Game - Akuro",
		"Game - Ashina",
		"Game - Black Huntsman",
		"Game - BlackBoneChieftain",
		"Game - Bunzo",
		"Game - Chiyo",
		"Game - Cinderfall Elder",
		"Game - Cinderfall Magistrate",
		"Game - CourtUltra",
		"Game - Daichi",
		"Game - Daigo",
		"Game - Doctor",
		"Game - Edelweiss",
		"Game - Endless Coil",
		"Game - Fumiyo",
		"Game - Fyran",
		"Game - Gate Keeper",
		"Game - Genji",
		"Game - Gennai",
		"Game - Gensai",
		"Game - Ginzo",
		"Game - Gonroku",
		"Game - Hachi",
		"Game - Hanbei",
		"Game - Hayate",
		"Game - Hayato",
		"Game - Heaven's Equal",
		"Game - Heita",
		"Game - Hisui",
		"Game - Hoshimi",
		"Game - Isao",
		"Game - Itoe",
		"Game - Itomaki",
		"Game - Jinza",
		"Game - Joen",
		"Game - Kaede",
		"Game - Kagenori",
		"Game - Kanetsugu",
		"Game - Kasane",
		"Game - Kiyomasa",
		"Game - Kojiro Uchida",
		"Game - Kokoro",
		"Game - Kokushin",
		"Game - Kuroe",
		"Game - Lord Death",
		"Game - Marionette",
		"Game - Mitsue",
		"Game - Mizube Elder",
		"Game - Mizube Magistrate",
		"Game - Mumyo",
		"Game - Nanao",
		"Game - Nenji",
		"Game - Oboro",
		"Game - Ochiba",
		"Game - Okuri",
		"Game - One Sea",
		"Game - Onmyōji",
		"Game - Ozrel",
		"Game - Portrait",
		"Game - Prisoner",
		"Game - Quintessent Sage",
		"Game - Raigen",
		"Game - Raika",
		"Game - Regardo",
		"Game - Remiel",
		"Game - Rensai",
		"Game - Rokuro",
		"Game - Ryugen",
		"Game - Sabaki",
		"Game - Sakon",
		"Game - Santa",
		"Game - Sayria",
		"Game - Sazare",
		"Game - Seigan",
		"Game - Senri",
		"Game - Shizue",
		"Game - Shura",
		"Game - Soen",
		"Game - Sojun",
		"Game - Sorae",
		"Game - Sotetsu",
		"Game - Sotetsu2",
		"Game - Sukemasa",
		"Game - Sukezo",
		"Game - Takanori",
		"Game - Tamon",
		"Game - Tatsuzo",
		"Game - Tenzen",
		"Game - Tetsujin",
		"Game - The Great Owl",
		"Game - The Unblessed",
		"Game - Three Flowers",
		"Game - Tokubei",
		"Game - Toragami",
		"Game - Tsukiyado Elder",
		"Game - Tsukiyado Magistrate",
		"Game - Tsukumo",
		"Game - Tsumuji",
		"Game - Tsuya",
		"Game - Umbral Elder",
		"Game - Umbral Magistrate",
		"Game - Uroko",
		"Game - Vaelor",
		"Game - Wind Dancer",
		"Game - Wolf",
		"Game - Yoichi",
		"Game - Yone",
	},
}

end)()

local v2 = (function()
local v2 = {}
local p6 = {Head = true, Torso = true, ["Left Arm"] = true, ["Right Arm"] = true, ["Left Leg"] = true, ["Right Leg"] = true, UpperTorso = true, LowerTorso = true, LeftUpperArm = true, LeftLowerArm = true, LeftHand = true, RightUpperArm = true, RightLowerArm = true, RightHand = true, LeftUpperLeg = true, LeftLowerLeg = true, LeftFoot = true, RightUpperLeg = true, RightLowerLeg = true, RightFoot = true}
local m38 = {Torso = "UpperTorso", ["Left Arm"] = "LeftUpperArm", ["Right Arm"] = "RightUpperArm", ["Left Leg"] = "LeftUpperLeg", ["Right Leg"] = "RightUpperLeg"}

function v2.Create(k46, n70, q57, m14, r35, v12, t36)
	local q53 = {}
	local p3 = nil
	local n9 = nil
	local q9 = {}
	local p11 = {}
	local k = false
	local function v9(v41, q49, t68, v32)
		table.insert(q9, {Object = v41, Property = q49, Value = v41[q49], Kind = v32})
		v41[q49] = t68
	end
	local function v53(v32)
		for p30 = #q9, 1, -1 do
			local m19 = q9[p30]
			if not v32 or m19.Kind == v32 then
				if m19.Object.Parent then
					m19.Object[m19.Property] = m19.Value
				end
				table.remove(q9, p30)
			end
		end
		for p30 = #p11, 1, -1 do
			if not v32 or p11[p30].Kind == v32 then
				p11[p30].Object:Destroy()
				table.remove(p11, p30)
			end
		end
	end
	local function m23()
		if not p3 then
			p3 = r35(m14.Encoded)
			assert(p3 and p3:FindFirstChild("Races") and p3:FindFirstChild("Outfits"), "The appearance asset bundle could not be loaded.")
		end
		return p3
	end
	local function q(t60, t45, v32)
		local q13 = t60:Clone()
		table.insert(p11, {Object = q13, Kind = v32})
		k = true
		q13.Parent = t45
		k = false
		return q13
	end
	local function q3(t60)
		local q13 = q(t60, n9, "Race")
		local p45 = q13:GetDescendants()
		if q13:IsA("BasePart") then
			table.insert(p45, q13)
		end
		for v71, r45 in p45 do
			if r45:IsA("LuaSourceContainer") or r45:IsA("Sound") or r45:IsA("Humanoid") then
				r45:Destroy()
			elseif r45:IsA("BasePart") then
				r45.Anchored = false
				r45.CanCollide = false
				r45.CanTouch = false
				r45.CanQuery = false
				r45.Massless = true
			end
		end
		local k38 = false
		for v71, t32 in q13:GetDescendants() do
			if t32:IsA("JointInstance") and (t32:GetAttribute("JBGMount") or not t32.Part0) then
				local k39 = t32:GetAttribute("JBGMount") or "Head"
				local n62 = n9:FindFirstChild(k39) or n9:FindFirstChild(m38[k39] or k39)
				if not t32.Part1 and t32.Parent:IsA("BasePart") then
					t32.Part1 = t32.Parent
				end
				if n62 and n62:IsA("BasePart") and t32.Part1 then
					t32.Part0 = n62
					t32.Part1.CFrame = n62.CFrame * t32.C0 * t32.C1:Inverse()
					k38 = true
				end
			end
		end
		local k25 = if q13:IsA("Accessory") then q13:FindFirstChild("Handle") elseif q13:IsA("BasePart") then q13 else q13:FindFirstChildWhichIsA("BasePart", true)
		if k25 and not k38 then
			local n3 = k25:FindFirstChildWhichIsA("Attachment")
			local k62 = n3 and n9:FindFirstChild(n3.Name, true)
			if k62 and k62:IsDescendantOf(q13) then
				k62 = nil
				for v71, r45 in n9:GetChildren() do
					if r45:IsA("BasePart") and r45:FindFirstChild(n3.Name) then
						k62 = r45[n3.Name]
						break
					end
				end
			end
			local n62 = if k62 then k62.Parent else n9:FindFirstChild("Head")
			if n62 then
				local r70 = Instance.new("Weld")
				r70.Part0 = n62
				r70.Part1 = k25
				r70.C0 = if k62 then k62.CFrame else CFrame.identity
				r70.C1 = if n3 then n3.CFrame else CFrame.identity
				k25.CFrame = n62.CFrame * r70.C0 * r70.C1:Inverse()
				r70.Parent = k25
			end
		end
	end
	local function t50(k39)
		if k39:sub(1, 7) == "Game - " then
			for v71, n62 in n70:GetDescendants() do
				if n62:IsA("Model") and n62 ~= n9 and n62:GetAttribute("Race") == k39:sub(8) and n62:FindFirstChild("Head") then
					return n62, true
				end
			end
		end
		local r63 = m23().Races:FindFirstChild(k39)
		assert(r63, "This native race needs a matching character loaded nearby: " .. k39)
		return r63, false
	end
	function q53.ApplyRace(k39)
		if not n9 then
			return
		end
		if k39 == "Original" then
			v53("Race")
			return
		end
		local r63, t35 = t50(k39)
		v53("Race")
		local n59 = r63:FindFirstChild("SkinColor")
		for v71, r45 in n9:GetChildren() do
			if r45:IsA("BasePart") and p6[r45.Name] then
				local m36 = t35 and r63:FindFirstChild(r45.Name)
				if n59 or m36 and m36:IsA("BasePart") then
					v9(r45, "Color", if n59 then n59.Value else m36.Color, "Race")
				end
			elseif r45.Name == "RaceParts" or r45:IsA("Accessory") and not (r45:FindFirstChild("Handle") and r45.Handle:FindFirstChild("HairAttachment")) then
				for v71, p46 in r45:GetDescendants() do
					if p46:IsA("BasePart") then
						v9(p46, "LocalTransparencyModifier", 1, "Race")
					end
				end
			end
		end
		local r26 = n9:FindFirstChild("Head")
		local m20 = if t35 then r63.Head:FindFirstChildOfClass("Decal") else r63:FindFirstChild("FaceDecal")
		if r26 and m20 then
			for v71, t15 in r26:GetChildren() do
				if t15:IsA("Decal") then
					v9(t15, "Transparency", 1, "Race")
				end
			end
			q(m20, r26, "Race")
		end
		local n25 = r63:FindFirstChild("HairColor")
		if n25 then
			for v71, r in n9:GetChildren() do
				local k25 = r:IsA("Accessory") and r:FindFirstChild("Handle")
				if k25 and k25:FindFirstChild("HairAttachment") then
					v9(k25, "Color", n25.Value, "Race")
					local p37 = k25:FindFirstChildOfClass("SpecialMesh")
					if p37 then
						v9(p37, "VertexColor", Vector3.new(n25.Value.R, n25.Value.G, n25.Value.B), "Race")
					end
				end
			end
		end
		local v46 = if t35 then r63:FindFirstChild("RaceParts") else r63
		if v46 then
			for v71, p46 in v46:GetChildren() do
				if p46:IsA("BasePart") or p46:IsA("Accessory") or p46:IsA("Model") then
					q3(p46)
				end
			end
		end
	end
	function q53.ApplyOutfit(k39)
		if not n9 then
			return
		end
		local r63 = if k39 ~= "Original" then m23().Outfits:FindFirstChild(k39) else nil
		assert(k39 == "Original" or r63, "Unknown clothing look: " .. k39)
		v53("Outfit")
		if not r63 then
			return
		end
		for v71, q10 in {"Shirt", "Pants"} do
			local q31 = r63:FindFirstChildOfClass(q10)
			if q31 then
				local p43 = n9:FindFirstChildOfClass(q10)
				local q49 = q10 .. "Template"
				if p43 then
					v9(p43, q49, q31[q49], "Outfit")
				else
					q(q31, n9, "Outfit")
				end
			end
		end
	end
	local function n2()
		if not n9 or not n9:FindFirstChild("Head") then
			return
		end
		for v71, m19 in {{q53.ApplyRace, q57.RaceAppearance}, {q53.ApplyOutfit, q57.OutfitAppearance}} do
			local k61, p20 = pcall(m19[1], m19[2])
			if not k61 then
				t36("Appearance · " .. tostring(p20))
			end
		end
	end
	local function v5(n62)
		v53()
		n9 = n62
		if n62 then
			v12(n62.ChildAdded, function(t10)
				if not k and n9 == n62 and (t10.Name == "Head" or t10:IsA("Shirt") or t10:IsA("Pants")) then
					n2()
				end
			end)
		end
		n2()
	end
	v12(k46.CharacterAdded, v5)
	v12(k46.CharacterRemoving, function()
		v5(nil)
	end)
	v5(k46.Character)
	function q53.Destroy()
		v53()
		n9 = nil
		if p3 then
			p3:Destroy()
		end
	end
	return q53
end

return v2

end)()

local v31 = (function()
local n30 = "09090c"
local m31 = "f2eee5"
local p63 = "ded9d1"
local v7 = "82745e"
local n27 = "ddcfb3"
local v39 = "bfb7b3"


local function v40(v32, t45, k39)
	local v41 = Instance.new(v32)
	v41.Name = k39
	v41.Parent = t45
	return v41
end

local function n24(t45, k11, n1, t66)
	local t61 = {}
	local v1 = {}
	local q53 = v40("UIGradient", t45, "Light")
	q53.Rotation = n1
	if k11 then
		for p30, t68 in k11 do
			table.insert(t61, ColorSequenceKeypoint.new((p30 - 1) / (#k11 - 1), Color3.fromHex(t68)))
		end
		q53.Color = ColorSequence.new(t61)
	end
	if t66 then
		for p30, t68 in t66 do
			table.insert(v1, NumberSequenceKeypoint.new((p30 - 1) / (#t66 - 1), t68))
		end
		q53.Transparency = NumberSequence.new(v1)
	end
	return q53
end

local function n11(v41, t68)
	if t68 == "Enamel" then
		v41:AddTag("Enamel")
	elseif type(t68) == "table" then
		v41.BackgroundColor3 = Color3.new(1, 1, 1)
		n24(v41, t68, 90)
	elseif t68 then
		v41.BackgroundColor3 = Color3.fromHex(t68)
	else
		v41.BackgroundTransparency = 1
	end
end

local function t7(t45, k39, t71, r71, r69, v25, t68, p71, v32)
	local r45 = v40(v32 or "Frame", t45, k39)
	r45.Size = UDim2.fromOffset(r69, v25)
	r45.Position = UDim2.fromOffset(t71, r71)
	r45.BorderSizePixel = 0
	if p71 then
		r45.ZIndex = p71
	end
	n11(r45, t68)
	if r45:IsA("ImageButton") then
		r45.AutoButtonColor = false
		r45.Image = ""
	elseif r45:IsA("ImageLabel") then
		r45.Image = ""
	end
	return r45
end

local function m53(r45, r50)
	v40("UICorner", r45, "Radius").CornerRadius = UDim.new(0, r50)
	return r45
end

local function v61(r45, t68, p70, t66)
	local q18 = v40("UIStroke", r45, "Edge")
	q18.LineJoinMode = if r45:FindFirstChildOfClass("UICorner") then Enum.LineJoinMode.Round else Enum.LineJoinMode.Miter
	q18.Thickness = p70 or 1
	if t66 then
		q18.Transparency = t66
	end
	if type(t68) == "table" then
		q18.Color = Color3.new(1, 1, 1)
		n24(q18, t68, 72)
	else
		q18.Color = Color3.fromHex(t68)
	end
	return q18
end

local function v63(t45, k39, t71, r71, r69, v25, q45, n64, t66, p71)
	local q33 = t7(t45, k39, t71, r71, r69, v25, nil, p71, "ImageLabel")
	q33.Image = "rbxasset://textures/" .. q45
	q33.ImageColor3 = Color3.fromHex(n64)
	q33.ImageTransparency = t66
	return q33
end

local function k24(t45, p70, k26, t42)
	local m40 = v63(t45, "Grain", 0, 0, p70, k26, "noise.dds", "d9c6ac", 1-t42, 4)
	m40.ScaleType = Enum.ScaleType.Tile
	m40.TileSize = UDim2.fromOffset(45, 45)
end

local function q45(t45, k39, v47, n64, n63, q33, t71, r71, r55, p55)
	local m57 = v40("Path2D", t45, k39)
	local r69, v25 = t45.Size.X.Offset, t45.Size.Y.Offset
	local t13 = {}
	for v71, p47 in v47 do
		table.insert(t13, Path2DControlPoint.new(UDim2.fromScale((t71 + r55 * p47[1]) / r69, (r71 + p55 * p47[2]) / v25), UDim2.fromScale(r55 * (p47[3] or 0) / r69, p55 * (p47[4] or 0) / v25), UDim2.fromScale(r55 * (p47[5] or 0) / r69, p55 * (p47[6] or 0) / v25)))
	end
	m57:SetControlPoints(t13)
	m57.Thickness = n63
	m57.ZIndex = q33
	m57.Color3 = Color3.fromHex(n64)
	m57.Visible = true
	return m57
end

local function v69(t45, k39, t71, r71, r69, v25, q63, k44, v1, q33)
	return v63(t45, k39, t71, r71, r69, v25, "particles/" .. q63 .. ".dds", k44, v1, q33)
end

local function v47(q34)
	local r65 = string.split(q34, " ")
	local p30 = 1
	local q53 = {}
	local function t51()
		p30 += 1
		return tonumber(r65[p30-1])
	end
	while p30 <= #r65 do
		local k39 = r65[p30]
		p30 += 1
		local r33 = q53[#q53]
		if k39 == "C" then
			local n32, t62, n49, n4, t71, r71 = t51(), t51(), t51(), t51(), t51(), t51()
			r33[5], r33[6] = n32-r33[1], t62-r33[2]
			table.insert(q53, {t71, r71, n49-t71, n4-r71})
		elseif k39 == "Q" then
			local n7, q14, t71, r71 = t51(), t51(), t51(), t51()
			r33[5], r33[6] = (n7-r33[1])*2/3, (q14-r33[2])*2/3
			table.insert(q53, {t71, r71, (n7-t71)*2/3, (q14-r71)*2/3})
		else
			assert(k39 == "M" or k39 == "L", k39)
			table.insert(q53, {t51(), t51()})
		end
	end
	return q53
end

local function k2(t71, r71, t, n4, n1, v23, m64)
	local q53 = {}
	local n66 = math.rad(n1)
	local n7, t55 = math.cos(n66), math.sin(n66)
	local m13 = math.ceil(math.abs(m64-v23)/42)
	local k60 = math.rad(m64-v23)/m13
	local t34 = 4/3*math.tan(k60/4)
	for p30 = 0, m13 do
		local t46 = math.rad(v23)+p30*k60
		local r67, k67 = math.cos(t46), math.sin(t46)
		local n14 = (-t*k67*n7-n4*r67*t55)*t34
		local k14 = (-t*k67*t55+n4*r67*n7)*t34
		table.insert(q53, {t71+t*r67*n7-n4*k67*t55, r71+t*r67*t55+n4*k67*n7, -n14, -k14, n14, k14})
	end
	return q53
end

local function k45(t45, t71, r71, r55, p55)
	return function(k39, q34, r27, p70, p71)
		return q45(t45, k39, if type(q34) == "string" then v47(q34) else q34, r27, p70, p71, t71, r71, r55, p55)
	end
end

local function v14(v17, k39, q34, r27, p70, p71)
	v17(k39.."Shadow", q34, n30, p70+2.25, p71)
	v17(k39, q34, r27, p70, p71+1)
end

local function p68(t45, k39, t71, r71, r69, v25, r27, t62, p71)
	local q33 = t7(t45, k39, t71, r71, r69, v25, nil, p71, "ImageLabel")
	q33.Image = "rbxasset://sky/cloudDetail.dds"
	q33.ImageColor3 = Color3.fromHex(r27)
	q33.ImageTransparency = t62
	return q33
end

local function m70(t45, r69, v25, v55)
	local n46 = p68(t45, "Oxide", 0, 0, r69, v25, "978882", 0.935, 1)
	n46.ScaleType = Enum.ScaleType.Tile
	n46.TileSize = UDim2.fromOffset(137+v55*7, 86+v55*2)
	n24(n46, nil, 82, {0.05, 0.74, 0.95, 0.55, 0.88, 0.06})
	local q54 = v63(t45, "Rub", 0, 0, r69, v25, "noise.dds", "ac9777", 0.93, 3)
	q54.ScaleType = Enum.ScaleType.Tile
	q54.TileSize = UDim2.fromOffset(121, 34)
	n24(q54, nil, 90, {0.12,0.93,0.98,0.98,0.86,0.17})
end

local function t70(t45, t71, r71, r69, k26, v29, v55, q33)
	local p50 = t7(t45, "Metal", t71, r71, r69, k26, v29, q33)
	n24(p50, {"776b5b","f7f0d7","99867c","f4f3e7","a89583","f5e8cb","c4af97","6d665f"}, if r69 > k26 then 0 else 90, {0.19,0.04,0.32,0.11,0.14,0.43,0.06,0.15})
	local k40 = v63(p50, "Nicks", 0, 0, r69, k26, "noise.dds", "eee0cf", 0.53, 2)
	k40.ScaleType = Enum.ScaleType.Tile
	k40.TileSize = UDim2.fromOffset(57+v55*4, 59+v55*2)
	return p50
end

local function t67(v56, v6)
	return Font.new("rbxasset://fonts/families/SourceSansPro.json", if v6 or v56 then Enum.FontWeight.Bold else Enum.FontWeight.Regular)
end

local function k32(t45, k39, t71, r71, r69, v25, q13, k58, n64, r1, n61, q33)
	local p21 = t7(t45, k39, t71, r71, r69, v25, nil, q33 or 6, "TextLabel")
	p21.FontFace = t67(n61 == "Book" or n61 == "Title", n61 == "Title" or n61 == "Bold")
	p21.Text = q13
	p21.AutoLocalize = false
	p21.TextSize = k58+2
	p21.TextColor3 = Color3.fromHex(n64)
	p21.TextXAlignment = if r1 == "Center" then Enum.TextXAlignment.Center elseif r1 == "Right" then Enum.TextXAlignment.Right else Enum.TextXAlignment.Left
	p21.TextYAlignment = Enum.TextYAlignment.Center
	return p21
end

local function k55(p23)
	v40("UIScale", p23, "AutoScale").Scale = 1
	return p23
end

local function q34(t45, t71, r71, p70, n64, m65, p71)
	local v66 = t7(t45, "Rule", t71, r71, p70, 1, n64, p71 or 3)
	n24(v66, nil, 0, m65 or {0.95, 0.34, 0.25, 0.34, 0.95})
	return v66
end

local function n13(t3, t71, r71, r55, p55, m66, v34)
	local q14 = k45(t3, t71, r71, r55, p55)
	local n8 = if m66 == "Leaf" then "M -1 16 L -1 9 L 2 9 L 2 6 L 5 6 L 5 3 L 9 3 L 9 0 L 16 0" else "M -1 12 L -1 7 L 3 7 L 3 4 L 7 4 L 7 -1 L 13 -1"
	v14(q14, "Step", n8, if v34 then "a19277" else "796d5d", 1.65, 2)
	v14(q14, "Cramp", "M -2 5 L -2 -1 L 4 -1 L 4 2 L 1 2", "716552", 1.55, 4)
	q14("Ridge", "M -2 3 L -2 -1 L 3 -1", if v34 then "cbbd9f" else "a2957e", 1.08, 7)
	q14("Bite", "M 3 7 L 5 7 L 5 5 L 7 5", if v34 then "e0cba5" else "a09274", 1.14, 7)
	if m66 == "Leaf" then
		v14(q14, "Braid", "M -3 13 L 2 13 L 2 10 Q 9 10 9 6 L 13 6 L 13 3 L 11 3", "766954", 1.38, 4)
		q14("Fillet", "M 4 10 Q 9 10 9 6 L 11 6", if v34 then "bbae90" else "93846b", 1.17, 7)
		q14("Chisel", "M -3 12 L 0 12", "ccb597", 1.18, 8)
	elseif m66 == "Foot" then
		q14("Plate", "M -3 0 L 3 0 L 4 1 L 7 1 L 7 -2 L 10 -2", "8a7b61", 1.4, 7)
		q14("Chisel", "M 0 8 L -3 8", "af9d7f", 1.25, 8)
	end
end

local function v10(t3, t71, r71, q16, k58)
	for v71, p58 in {-1,1} do
		local q14 = k45(t3, t71, r71, p58*k58, q16)
		v14(q14, "Staple", "M 0 3 L 15 3 L 15 -2 L 18 -2 L 18 2 L 25 2 L 25 5", "827561", 1.35, 3)
		q14("Scratch", "M 0 3 L 11 3", "b6aa90", 1.1, 6)
		q14("Dent", "M 15 -2 L 15 5 L 11 5", "b5a485", 1.2, 6)
		q14("Latch", "M 21 3 L 26 3 L 26 -1", "c0ae8d", 1.13, 6)
	end
end

local function m44(t45, k39, t71, r71, r69, v25, m32, p71)
	local m61 = t7(t45, k39, t71, r71, r69, v25, {"100f10","100f10","0b0b0c","0c0b0b","131111"}, p71 or 1)
	m61.BackgroundTransparency = if m32 then 0.135 else 0.19
	v61(m61, "060608", 2.8, 0)
	local t3 = t7(m61, "Metalwork", 0, 0, r69, v25, nil, 5)
	t70(t3, 0, 0, r69, 1, "bcae8c", 1, 1)
	t70(t3, 0, v25-1, r69, 1, "a69b83", 4, 1)
	t70(t3, 0, 1, 1, v25-2, "c1b292", 5, 1)
	t70(t3, r69-1, 1, 1, v25-2, "ad9a81", 3, 1)
	local k30 = t7(t3, "Lining", 3, 3, r69-6, v25-6, nil, 1)
	v61(k30, "574d42", 1.0, 0.78)
	m70(m61, r69, v25, r69%9)
	k24(m61, r69, v25, if m32 then 0.02 else 0.015)
	if m32 then
		v69(m61, "Patina", 1, 2, r69/2, v25-3, "fire_main", "745361", 0.88, 2)
		v69(m61, "Scuff", r69*0.52, v25*0.21, r69*0.47, v25*0.78, "smoke_main", "3e3442", 0.73, 2)
	end
	for v71, p58 in {-1,1} do
		local m33 = if p58 == 1 then 1 else r69-1
		for v71, v58 in {-1,1} do
			local q65 = if v58 == 1 then 1 else v25-1
			n13(t3, m33, q65, p58, v58, "Clip", p58 == 1)
			
		end
		v10(t3, r69/2, if p58 == 1 then 0 else v25, p58, if m32 then 0.92 else 0.78)
	end
	return m61
end

local function q7(t45, k39, t71, r71, r69, v25)
	local m20 = t7(t45, k39, t71, r71, r69, v25, nil, 7, "ImageButton")
	m20.AutoButtonColor = false
	m20.Active = true
	return m20
end

local function n65(t45, m57, r69, v25)
	local n18 = t7(t45, "Hover", 0, 0, r69, v25, nil, 16)
	n18:AddTag("LitEdge")
	local v17 = k45(n18, 0, 0, 1, 1)
	v14(v17, "Outline", m57, "cf9efa", 2.6, 1)
	v17("Shine", m57, "ffefff", 1.05, 3)
	return n18
end

local function p60(r69, v25, q14)
	return {{q14, 0}, {r69-q14, 0}, {r69, q14}, {r69, v25-q14}, {r69-q14, v25}, {q14, v25}, {0, v25-q14}, {0, q14}, {q14, 0}}
end

local function m59(t45, k39, t71, r71, r69, v25)
	local m20 = q7(t45, k39, t71, r71, r69, v25)
	local t31 = t7(m20, "Inset", 1, 1, r69-2, v25-2, "10100e", 1)
	v61(t31, "837b6c", 1, 0.22)
	for v71, t in {-1,1} do
		for v71, n4 in {-1,1} do
			local v17 = k45(m20, if t == 1 then 0 else r69, if n4 == 1 then 0 else v25, t, n4)
			v14(v17, "Hinge", "M 1 5 L 1 1 L 5 1 L 5 3", "a49a87", 1.12, 2)
		end
	end
	n65(m20, p60(r69, v25, 3), r69, v25)
	return m20
end

local function m11(t45, k39, t71, r71, r69, v25, k64, n64)
	local m20 = m59(t45, k39, t71, r71, r69, v25)
	k32(m20, "Label", 3, 0, r69-6, v25, k64, 13, n64, "Center", "Bold", 6)
	return m20
end

local function v70(r25, r69, v25, n57)
	local v16 = t7(r25, "Dim", 0, 0, 0, 0, "0b080e", 1)
	v16.Size = UDim2.fromScale(1,1)
	v16.BackgroundTransparency = n57
	local p23 = k55(t7(r25, "Window", 0, 0, r69, v25, nil, 2, "CanvasGroup"))
	p23.AnchorPoint = Vector2.new(0.5, 0.5)
	p23.Position = UDim2.fromScale(0.5, 0.5)
	m44(p23, "Panel", 4, 4, r69-8, v25-8, true, 1)
	return p23
end

local function k23(t45, t71, r71, k58, n64)
	local t3 = t7(t45, "Gear", t71-k58/2, r71-k58/2, k58, k58, nil, 7)
	local p9 = k58/2
	for n29=0,7 do
		local n1 = math.pi*n29/4
		local v65 = t7(t3, "Tooth", 0, 0, 0, 0, n64, 3)
		v65.Size = UDim2.fromScale(0.20,0.18)
		v65.AnchorPoint = Vector2.new(0.5,0.5)
		v65.Position = UDim2.fromScale(0.5+0.38*math.cos(n1), 0.5+0.38*math.sin(n1))
		v65.Rotation = n29*45
	end
	local p29 = m53(t7(t3, "Hub", 0, 0, 0, 0, n64, 4), k58)
	p29.Position = UDim2.fromScale(0.14,0.14)
	p29.Size = UDim2.fromScale(0.72,0.72)
	local q6 = m53(t7(t3, "Bore", 0, 0, 0, 0, "191513", 5), k58)
	q6.Position = UDim2.fromScale(0.335,0.335)
	q6.Size = UDim2.fromScale(0.33,0.33)
	k45(t3, p9, p9, 1, 1)("Light", k2(0,0,k58*0.302,k58*0.302,0,190,268), "eddcbc", 1, 6)
end

local v31 = {}

function v31.Create(q57, v12, t65, v67, v57, t24, k56, m56, v24, p57, p24, r57, q2, n56, t57)
	local k66 = game:GetService("TweenService")
	local r25 = Instance.new("ScreenGui")
	r25.Name = "RequiemAutoParry"
	r25.DisplayOrder = 150
	r25.ResetOnSpawn = false
	r25.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	r25.ScreenInsets = Enum.ScreenInsets.DeviceSafeInsets
	local p23 = v70(r25, 420, 280, 1)
	p23.ClipsDescendants = true
	p23:SetAttribute("ExpandedHeight", 280)
	k23(p23, 42, 27, 18, n27)
	local k64 = k32(p23, "Title", 60, 12, 215, 30, "JBG HUB", 18, m31, "Left", "Bold")
	k64.Active = true
	local k4 = m11(p23, "Hide", 321, 15, 70, 23, "Hide", p63)
	local v62 = t7(p23, "Tabs", 24, 48, 372, 27, nil, 7)
	local n44 = t7(p23, "Pages", 28, 98, 364, 129, nil, 6)
	local m26 = {Config = 280, Visuals = 530, Misc = 280, Activity = 400}
	local p53 = nil
	local n10 = nil
	local q66 = nil
	local r37 = {}
	local function v11()
		n10.Visible = false
		q66.Visible = false
		for v71, t37 in r37 do
			t37.Visible = false
		end
	end
	local v44 = {}
	for p30, k39 in {"Config", "Visuals", "Misc", "Activity"} do
		local r62 = m11(v62, k39, (p30 - 1) * 94, 0, 90, 26, k39, if p30 == 1 then m31 else v39)
		r62.Label.TextSize = 13
		r62.ImageTransparency = 1
		r62.Inset.BackgroundTransparency = 0.45
		r62.Inset.BackgroundColor3 = Color3.fromHex(if p30 == 1 then "50412d" else "10100e")
		local v = t7(r62, "Rule", 1, 25, 88, 1, "d2bb8a", 9)
		n24(v, nil, 0, {1, 0.48, 0, 0.48, 1})
		v.Visible = p30 == 1
		local p44 = t7(n44, k39, 0, 0, 364, 357, nil, 6)
		p44.Visible = p30 == 1
		v44[k39] = r62
		v12(r62.Activated, function()
			v11()
			p53(m26[k39])
			for q44, q7 in v44 do
				n44[q44].Visible = q44 == k39
				q7.Rule.Visible = q44 == k39
				q7.Label.TextColor3 = Color3.fromHex(if q44 == k39 then m31 else v39)
				q7.Inset.BackgroundColor3 = Color3.fromHex(if q44 == k39 then "50412d" else "10100e")
			end
		end)
	end
	local t17 = q34(p23, 24, 85, 372, v7)
	v10(t17, 186, 0, 1, 0.65)
	local p13 = {}
	local function m24(p44, k39, q8, t71, r71, r69, v25)
		local m24 = t7(p44, k39, t71, r71, r69, v25, n30, 6)
		m24.BackgroundTransparency = 0.4
		v61(m24, v7, 1, 0.4)
		local p26 = k32(m24, "Heading", 10, -9, #q8 * 7 + 16, 18, q8, 11, m31, "Center", "Bold", 7)
		p26.BackgroundColor3 = Color3.fromHex(n30)
		p26.BackgroundTransparency = 0
		return m24
	end
	local function r54(p44, k39, t71, r71, q8, m7)
		local r54 = t7(p44, k39 .. "Row", t71, r71, 148, 24, nil, 6)
		k32(r54, "Label", 24, 0, 124, 24, q8, 11, p63)
		local m12 = m59(r54, "Toggle", 0, 4, 16, 16)
		m12.ImageTransparency = 1
		local m9 = t7(m12, "Check", 0, 0, 16, 16, nil, 8)
		m9.Visible = q57[k39]
		local v17 = k45(m9, 0, 0, 0.73, 0.73)
		v17("Shadow", "M 5 11 L 10 16 L 17 6", "5a5844", 3, 1)
		v17("Tick", "M 5 10 L 10 15 L 17 5", "e6d3ab", 2, 2)
		p13[k39] = m9
		v12(m12.Activated, m7)
		return r54
	end
	m24(n44.Config, "ParryGroup", "Config", 4, 7, 172, 108)
	m24(n44.Config, "ClassGroup", "Class Config", 188, 7, 172, 108)
	r54(n44.Config, "Enabled", 16, 27, "Auto Parry", t65)
	local k10 = m11(n44.Config, "ClassPicker", 200, 27, 148, 23, q57.ClassConfig, p63)
	k10.Label.TextSize = 13
	k10.Label.Size = UDim2.fromOffset(126, 23)
	k45(k10, 134, 9, 1, 1)("Chevron", "M 0 0 L 4 4 L 8 0", p63, 1.5, 9)
	n10 = t7(n44.Config, "ClassMenu", 200, 52, 148, 27, n30, 12)
	n10.Visible = false
	v61(n10, v7, 1, 0.3)
	local v18 = m11(n10, "Edelweiss", 2, 2, 144, 23, "Edelweiss", m31)
	v18.Label.TextSize = 13
	v12(k10.Activated, function()
		n10.Visible = not n10.Visible
	end)
	v12(v18.Activated, function()
		k56("Edelweiss")
		n10.Visible = false
	end)
	local q26 = r54(n44.Config, "AutoHeartpiercer", 200, 62, "Auto Heartpiercer\nTiming", function()
		m56(not q57.AutoHeartpiercer)
	end)
	q26.Size = UDim2.fromOffset(148, 36)
	q26.Label.Size = UDim2.fromOffset(124, 36)
	q26.Label.TextSize = 12
	for p30, v32 in {"Player", "Mob"} do
		local t56 = m24(n44.Visuals, v32 .. "Group", v32 .. " ESP", 4 + (p30 - 1) * 184, 7, 172, 154)
		for p54, n42 in {{"ESP", "Enabled"}, {"Nametag", "Nametag"}, {"HealthBar", "Health bar"}, {"NumericalHP", "Numerical HP"}, {"Distance", "Distance (m)"}} do
			local k39 = v32 .. n42[1]
			r54(t56, k39, 12, 20 + (p54 - 1) * 24, n42[2], function()
				v57(k39, not q57[k39])
			end)
		end
	end
	m24(n44.Visuals, "ItemsGroup", "Trinket ESP", 4, 179, 356, 88)
	r54(n44.Visuals, "TrinketESP", 16, 195, "Trinket ESP", function()
		v57("TrinketESP", not q57.TrinketESP)
	end)
	local n21 = m11(n44.Visuals, "TrinketFilter", 16, 231, 148, 23, "Show items (0)", p63)
	n21.Label.TextSize = 12
	n21.Label.Size = UDim2.fromOffset(126, 23)
	k45(n21, 134, 9, 1, 1)("Chevron", "M 0 0 L 4 4 L 8 0", p63, 1.5, 9)
	q66 = t7(n44.Visuals, "TrinketMenu", 4, 0, 356, 128, n30, 12)
	q66.Visible = false
	v61(q66, v7, 1, 0.3)
	k32(q66, "Heading", 12, 4, 220, 22, "Show selected items", 11, m31, "Left", "Bold", 7)
	local r17 = m11(q66, "Done", 280, 4, 64, 22, "Done", p63)
	local m55 = t7(q66, "Search", 12, 31, 332, 21, "171515", 7, "TextBox")
	m55.FontFace = t67(false, false)
	m55.Text = ""
	m55.PlaceholderText = "Search trinkets"
	m55.TextSize = 13
	m55.TextColor3 = Color3.fromHex(p63)
	m55.PlaceholderColor3 = Color3.fromHex(v39)
	m55.ClearTextOnFocus = false
	local r10 = t7(q66, "Choices", 12, 57, 332, 64, nil, 7, "ScrollingFrame")
	r10.ScrollBarThickness = 3
	r10.ScrollBarImageColor3 = Color3.fromHex(v7)
	r10.ScrollingDirection = Enum.ScrollingDirection.Y
	local function k21()
		local m13 = 0
		for v71 in q57.SelectedTrinkets do
			m13 += 1
		end
		n21.Label.Text = "Show items (" .. m13 .. ")"
	end
	local function n47()
		r10:ClearAllChildren()
		local m13 = 0
		for v71, k39 in v24() do
			if not k39:lower():find(m55.Text:lower(), 1, true) then
				continue
			end
			local n42 = q7(r10, k39, 0, m13 * 23, 320, 22)
			k32(n42, "Label", 23, 0, 293, 22, k39, 11, p63)
			local m9 = t7(n42, "Check", 0, 3, 15, 15, "181615", 7)
			v61(m9, v7, 1, 0.3)
			local q36 = t7(m9, "Mark", 0, 0, 15, 15, nil, 8)
			q36.Visible = q57.SelectedTrinkets[k39] == true
			k45(q36, 0, 0, 0.7, 0.7)("Tick", "M 5 10 L 10 15 L 17 5", "e6d3ab", 2, 1)
			n42.Activated:Connect(function()
				p57(k39, not q57.SelectedTrinkets[k39])
				q36.Visible = q57.SelectedTrinkets[k39] == true
				k21()
			end)
			m13 += 1
		end
		r10.CanvasSize = UDim2.fromOffset(0, m13 * 23)
	end
	v12(n21.Activated, function()
		local r42 = not q66.Visible
		v11()
		q66.Visible = r42
		if q66.Visible then
			k21()
			n47()
		end
	end)
	v12(m55:GetPropertyChangedSignal("Text"), n47)
	v12(r17.Activated, function()
		q66.Visible = false
	end)
	local function r46(k39, q8, t71, r71, p70, r24, r56, p10, p39)
		local m12 = m11(n44.Visuals, k39, t71, r71, p70, 23, q8, p63)
		m12.Label.TextSize = 12
		m12.Label.Size = UDim2.fromOffset(p70 - 22, 23)
		m12.Label.TextTruncate = Enum.TextTruncate.AtEnd
		k45(m12, p70 - 14, 9, 1, 1)("Chevron", "M 0 0 L 4 4 L 8 0", p63, 1.5, 9)
		local t37 = t7(n44.Visuals, k39 .. "Menu", 4, 7, 356, 240, n30, 12)
		t37.Visible = false
		table.insert(r37, t37)
		v61(t37, v7, 1, 0.3)
		k32(t37, "Heading", 12, 4, 250, 22, if p39 then "Hide selected rarities" else q8, 11, m31, "Left", "Bold", 7)
		local r17 = m11(t37, "Done", 280, 4, 64, 22, "Done", p63)
		local m55 = t7(t37, "Search", 12, 31, 332, 21, "171515", 7, "TextBox")
		m55.FontFace = t67(false, false)
		m55.Text = ""
		m55.PlaceholderText = "Search"
		m55.TextSize = 13
		m55.TextColor3 = Color3.fromHex(p63)
		m55.ClearTextOnFocus = false
		local r10 = t7(t37, "Choices", 12, 57, 332, 175, nil, 7, "ScrollingFrame")
		r10.ScrollBarThickness = 3
		r10.ScrollBarImageColor3 = Color3.fromHex(v7)
		r10.ScrollingDirection = Enum.ScrollingDirection.Y
		local function q47()
			r10:ClearAllChildren()
			local m13 = 0
			for v71, k39 in r24() do
				if not k39:lower():find(m55.Text:lower(), 1, true) then
					continue
				end
				local n42 = q7(r10, k39, 0, m13 * 23, 320, 22)
				k32(n42, "Label", 23, 0, 293, 22, k39, 11, p63)
				local q36 = t7(n42, "Check", 0, 3, 15, 15, "181615", 7)
				v61(q36, v7, 1, 0.3)
				local k63 = t7(q36, "Tick", 0, 0, 15, 15, nil, 8)
				k63.Visible = r56(k39)
				k45(k63, 0, 0, 0.7, 0.7)("Path", "M 5 10 L 10 15 L 17 5", "e6d3ab", 2, 1)
				n42.Activated:Connect(function()
					if p10(k39) ~= false then
						k63.Visible = r56(k39)
						if not p39 then
							m12.Label.Text = k39
							t37.Visible = false
						end
					end
				end)
				m13 += 1
			end
			r10.CanvasSize = UDim2.fromOffset(0, m13 * 23)
		end
		v12(m12.Activated, function()
			local r42 = not t37.Visible
			v11()
			t37.Visible = r42
			if r42 then
				q47()
			end
		end)
		v12(m55:GetPropertyChangedSignal("Text"), q47)
		v12(r17.Activated, function()
			t37.Visible = false
		end)
		return m12
	end
	local k50 = nil
	k50 = r46("RarityFilter", "Hide rarities (0)", 200, 231, 148, p24, function(k39)
		return q57.HiddenRarities[k39] == true
	end, function(k39)
		r57(k39, not q57.HiddenRarities[k39])
		local m13 = 0
		for v71 in q57.HiddenRarities do
			m13 += 1
		end
		k50.Label.Text = "Hide rarities (" .. m13 .. ")"
	end, true)
	local v27 = 0
	for v71 in q57.HiddenRarities do
		v27 += 1
	end
	k50.Label.Text = "Hide rarities (" .. v27 .. ")"
	k21()
	m24(n44.Visuals, "AppearanceGroup", "Race Appearance", 4, 285, 356, 86)
	k32(n44.Visuals, "RaceLabel", 16, 301, 60, 23, "Race", 11, p63)
	k32(n44.Visuals, "OutfitLabel", 16, 335, 60, 23, "Outfit", 11, p63)
	r46("RacePicker", q57.RaceAppearance, 88, 301, 260, function()
		return q2.Races
	end, function(k39)
		return q57.RaceAppearance == k39
	end, function(k39)
		return n56("Race", k39)
	end, false)
	r46("OutfitPicker", q57.OutfitAppearance, 88, 335, 260, function()
		return q2.Outfits
	end, function(k39)
		return q57.OutfitAppearance == k39
	end, function(k39)
		return n56("Outfit", k39)
	end, false)
	m24(n44.Misc, "TimersGroup", "Timers", 4, 7, 172, 108)
	local t23 = k32(n44.Misc, "Foundry", 12, 17, 156, 20, "<b>Foundry:</b> Unavailable", 11, p63)
	t23.RichText = true
	m24(n44.Misc, "ExtraGroup", "Extra", 188, 7, 172, 108)
	local p48 = r54(n44.Misc, "AutoOpenPresents", 200, 27, "Auto Open All\nPresents", function()
		t57(not q57.AutoOpenPresents)
	end)
	p48.Size = UDim2.fromOffset(148, 36)
	p48.Label.Size = UDim2.fromOffset(124, 36)
	m24(n44.Activity, "SessionGroup", "Session", 4, 7, 356, 108)
	m24(n44.Activity, "LogGroup", "Log", 4, 128, 356, 108)
	local q13 = m11(n44.Activity, "CopyLog", 244, 1, 100, 22, "Copy log", p63)
	v12(q13.Activated, function()
		local r16 = t24()
		if r16 == "" then
			q13.Label.Text = "No log yet"
		else
			setclipboard(r16)
			q13.Label.Text = "Copied"
		end
	end)
	local r14 = k32(n44.Activity, "Counters", 16, 26, 332, 32, "Observed 0   Incoming 0\nSent 0   Confirmed 0", 11, n27)
	local t16 = k32(n44.Activity, "Detail", 16, 64, 332, 35, "Waiting for an attack", 11, v39)
	t16.TextWrapped = true
	t16.TextYAlignment = Enum.TextYAlignment.Top
	local r21 = t7(n44.Activity, "Feed", 12, 146, 340, 82, nil, 6, "ScrollingFrame")
	r21.ScrollBarThickness = 3
	r21.ScrollBarImageColor3 = Color3.fromHex(v7)
	r21.CanvasSize = UDim2.fromOffset(0, 0)
	r21.AutomaticCanvasSize = Enum.AutomaticSize.Y
	r21.ScrollingDirection = Enum.ScrollingDirection.Y
	local m27 = k32(r21, "History", 0, 0, 328, 0, "", 12, p63)
	m27.AutomaticSize = Enum.AutomaticSize.Y
	m27.TextYAlignment = Enum.TextYAlignment.Top
	m27.TextWrapped = true
	local n22 = q34(p23, 24, 287, 372, v7)
	n22.Position = UDim2.new(0, 24, 1, -53)
	local m60 = m11(p23, "Unload", 258, 299, 134, 28, "DESTRUCTION", p63)
	m60.Position = UDim2.new(0, 258, 1, -41)
	v12(k4.Activated, function()
		r25.Enabled = false
	end)
	v12(m60.Activated, v67)
	for v71, v41 in r25:GetDescendants() do
		if v41:IsA("GuiButton") and v41:FindFirstChild("Hover") then
			v41.Hover.Visible = false
			v12(v41.MouseEnter, function()
				v41.Hover.Visible = true
			end)
			v12(v41.MouseLeave, function()
				v41.Hover.Visible = false
			end)
		end
	end
	local v42 = nil
	p53 = function(k26)
		if v42 then
			v42:Cancel()
		end
		if p23:GetAttribute("ExpandedHeight") ~= k26 then
			p23.Panel:Destroy()
			m44(p23, "Panel", 4, 4, 412, k26 - 8, true, 1)
		end
		p23:SetAttribute("ExpandedHeight", k26)
		p23.Size = UDim2.fromOffset(420, k26)
		n44.Size = UDim2.fromOffset(364, k26 - 151)
	end
	local function r42()
		if v42 then
			v42:Cancel()
		end
		local k26 = p23:GetAttribute("ExpandedHeight")
		if p23.Size.Y.Offset == k26 then
			p23.Size = UDim2.fromOffset(420, 18)
		end
		v42 = k66:Create(p23, TweenInfo.new(0.4, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {Size = UDim2.fromOffset(420, k26)})
		v42:Play()
	end
	v12(r25:GetPropertyChangedSignal("Enabled"), function()
		if r25.Enabled then
			r42()
		elseif v42 then
			v11()
			v42:Cancel()
		end
	end)
	r42()
	local k34 = {}
	return {
		Gui = r25,
		Frame = p23,
		Title = k64,
		Counters = r14,
		Detail = t16,
		SetFoundry = function(q8, p7)
			t23.Text = q8:gsub("^Foundry:", "<b>Foundry:</b>", 1)
			t23.TextColor3 = Color3.fromHex(if p7 then "ff5555" else p63)
		end,
		SetClass = function(k39)
			k10.Label.Text = k39
		end,
		StopAnimation = function()
			if v42 then
				v42:Cancel()
			end
		end,
		Set = function(k39, t68)
			if p13[k39] then
				p13[k39].Visible = t68
			end
		end,
		Log = function(v37)
			table.insert(k34, 1, v37)
			if #k34 > 5 then
				table.remove(k34)
			end
			m27.Text = table.concat(k34, "\n")
		end,
	}
end

return v31

end)()

local r47 = game:GetService("Players")
local k52 = game:GetService("ReplicatedStorage")
local n54 = game:GetService("RunService")
local q67 = game:GetService("UserInputService")
local p25 = game:GetService("GuiService")
local m1 = game:GetService("AnimationClipProvider")
local m35 = r47.LocalPlayer
assert(m35, "Run this in the Roblox client after joining Requiem.")
assert(type(getgenv) == "function", "The executor must expose getgenv().")

local t20 = getgenv()
if t20.RequiemAutoParry then
	t20.RequiemAutoParry.Unload()
end

local q57 = {
	Enabled = false,
	PlayerESP = false,
	PlayerNametag = true,
	PlayerHealthBar = true,
	PlayerNumericalHP = true,
	PlayerDistance = true,
	MobESP = false,
	MobNametag = true,
	MobHealthBar = true,
	MobNumericalHP = true,
	MobDistance = true,
	TrinketESP = false,
	SelectedTrinkets = {},
	HiddenRarities = {},
	RaceAppearance = "Original",
	OutfitAppearance = "Original",
	AutoOpenPresents = false,
	WindowPosition = {},
	ClassConfig = "Edelweiss",
	AutoHeartpiercer = false,
	LeadMs = 65,
	Range = 14,
	Cone = 160,
	Height = 8,
	MenuKey = Enum.KeyCode.RightBracket,
	ToggleKey = Enum.KeyCode.LeftBracket,
	Overrides = {},
}

local p61 = p12.Create(m35, game.GameId, q57, game:GetService("HttpService"), {Read = readfile, Write = writefile, Exists = isfile})
local q35, r12 = true, nil
if p61.Available then
	q35, r12 = pcall(p61.Load)
end
local n55 = q57.AutoHeartpiercer
q57.AutoHeartpiercer = false

local r13 = {
	Settings = q57,
	Alive = true,
	Detected = 0,
	SkillDetected = 0,
	Incoming = 0,
	Sent = 0,
	Confirmed = 0,
	Unmatched = 0,
	Missing = 0,
	Connections = {},
	Entities = {},
	Tracks = {},
	SkillActions = {},
	PendingAnimations = {},
	Catalog = {},
	KnownAnimations = {},
	SkillNames = {},
	Unlisted = {},
	Foundry = {},
	NPCs = {},
	BossAnimations = {},
	RedLineIds = {},
	NativeCues = {},
	BossCues = {},
	PuppetCues = {},
	Projectiles = {},
	Launchers = {},
	SkillCues = {},
	SkillList = {},
	SkillCounts = {},
	Diagnostics = {},
	Clips = {},
	Requests = {},
	Focused = false,
	Ping = 0,
}

local p67 = nil
local t69 = nil
local k13 = nil
local p42 = nil
local m5 = nil
local r40 = nil
local t11 = nil
local m10 = nil
local t27 = nil
local t44 = nil
local k5 = nil
local t25 = nil
local t21 = nil
local t19 = nil
local m2 = nil
local p49 = nil
local t40 = {}
local n26 = nil
local r28 = {"Hit", "hit", "HitFrame", "hit_frame", "Damage", "damage"}
for v71, t48 in {"Hit", "hit", "Damage", "damage"} do
	for p30 = 1, 12 do
		table.insert(r28, t48 .. p30)
	end
end

local function v12(q58, m7)
	local q12 = q58:Connect(m7)
	table.insert(r13.Connections, q12)
	return q12
end

local function t36(v37)
	if p67 then
		p67.Log(v37)
	end
end

local function q55()
	if p61.Available then
		local k61, p20 = pcall(p61.Save)
		if not k61 then
			t36("Settings save failed · " .. tostring(p20))
		end
	end
end

local function t47(n62)
	return n62 ~= m35.Character and n62:IsA("Model") and r47:GetPlayerFromCharacter(n62) ~= nil
end

local function q27(n62)
	if not t47(n62) then
		return false
	end
	local n9 = m35.Character
	local q25 = n9 and n9:FindFirstChild("HumanoidRootPart")
	local m62 = n39.Root(n62)
	return not q25 or not m62 or (m62.CFrame.Position - q25.CFrame.Position).Magnitude > 60
end

local function n65(p, n51, v52, m16)
	if q27(p.Target) then
		return
	end
	if p.LastReason == n51 and p.LastHitIndex == p.HitIndex then
		return
	end
	p.LastReason = n51
	p.LastHitIndex = p.HitIndex
	local q34 = string.format("%s · %s · %s", p.TimingName or p.Data.Name, p.Target.Name, n51)
	if p.HitIndex then
		q34 ..= string.format(" · hit %d/%d", p.HitIndex, p.HitCount)
	end
	if v52 then
		q34 ..= string.format(" · %.0f ms", v52 * 1000)
	end
	if m16 then
		q34 ..= string.format(" · %.1f studs / %d", m16, q57.Range)
	end
	if n51 == "No contact timing" and p.Id then
		q34 ..= " · animation " .. p.Id
		local q10 = p.Target:GetAttribute("Class")
		if type(q10) == "string" then
			q34 ..= " · class " .. q10
		end
	end
	if n51:find("Parry cooldown", 1, true) then
		local v13 = m10.getCooldown("Parry")
		if v13 then
			q34 ..= string.format(" · cooldown left %.0f ms · speed %.2f · paused %s", math.max((v13.duration - v13.elapsed) / math.max(v13.speed, 0.01), 0) * 1000, v13.speed, tostring(v13.paused))
		else
			q34 ..= " · cooldown timer unavailable"
		end
		q34 ..= " · server flag " .. tostring(m10.ServerCooldowns.Parry == true)
	end
	table.insert(r13.Diagnostics, string.format("%.3f · %s", os.clock(), q34))
	if #r13.Diagnostics > 256 then
		table.remove(r13.Diagnostics, 1)
	end
	t36(q34)
end

function r13.GetDiagnostics()
	return table.concat(r13.Diagnostics, "\n")
end

local function t14(p, p21)
	local k39 = p.Skill
	if not k39 and p.SkillAction then
		k39 = p.SkillAction.Skill
	end
	if not k39 and r13.SkillList[p.Data.Name] then
		k39 = p.Data.Name
	end
	if k39 then
		r13.SkillCounts[k39] = r13.SkillCounts[k39] or {}
		r13.SkillCounts[k39][p21] = (r13.SkillCounts[k39][p21] or 0) + 1
	end
end

function r13.GetSkillCoverage()
	local v54 = {}
	for k39, m19 in r13.SkillList do
		local m29, q51 = {}, {}
		for k29, k3 in r13.Catalog do
			if k3.Skills[k39] then
				table.insert(m29, k29)
				if #k3.Times > 0 then
					table.insert(q51, k29)
				end
			end
		end
		table.sort(m29)
		table.sort(q51)
		table.insert(v54, {Skill = k39, Passive = m19.Passive == true, AnimationIds = m29, TimingReady = q51, NativeRoutes = p59.Routes(k39), Observed = r13.SkillCounts[k39] or {}, LiveVerified = false})
	end
	table.sort(v54, function(r22, r33)
		return r22.Skill < r33.Skill
	end)
	return v54
end

local function n36(p)
	local n8 = p.SkillAction or p
	if n8.Incoming then
		p.Incoming = true
		return
	end
	p.Incoming = true
	n8.Incoming = true
	r13.Incoming += 1
	t14(p, "Incoming")
	n65(n8, "Incoming")
end

local function p52()
	if not t25 then
		return
	end

	local p = t25
	t25 = nil
	if m35.Character == p.Character and not r40.Held then
		local k61, p20 = pcall(m5.FireServer, m5, false)
		if not k61 then
			t21 = "Guard release failed: " .. tostring(p20)
		end
	end
end

function r13.SetEnabled(r19)
	q57.Enabled = r19 == true and t21 == nil
	if not q57.Enabled then
		p52()
	end
	if p67 then
		p67.Set("Enabled", q57.Enabled)
	end
	q55()
end

function r13.SetVisual(k39, r19)
	if not table.find({"PlayerESP", "PlayerNametag", "PlayerHealthBar", "PlayerNumericalHP", "PlayerDistance", "MobESP", "MobNametag", "MobHealthBar", "MobNumericalHP", "MobDistance", "TrinketESP"}, k39) then
		return
	end
	q57[k39] = r19 == true
	if t69 and (k39 == "PlayerESP" or k39 == "MobESP" or k39 == "TrinketESP") then
		t69.Refresh()
	end
	if p67 then
		p67.Set(k39, q57[k39])
	end
	q55()
end

function r13.SetClassConfig(k39)
	if k39 ~= "Edelweiss" then
		return
	end
	q57.ClassConfig = k39
	p67.SetClass(k39)
	q55()
end

function r13.SetTrinketSelected(k39, r56)
	q57.SelectedTrinkets[k39] = if r56 then true else nil
	q55()
end

function r13.SetRarityHidden(k39, p27)
	q57.HiddenRarities[k39] = if p27 then true else nil
	q55()
end

function r13.SetAppearance(v32, k39)
	local k42 = if v32 == "Race" then q2.Races else q2.Outfits
	if not table.find(k42, k39) then
		return false
	end
	local k61, p20 = pcall(if v32 == "Race" then k13.ApplyRace else k13.ApplyOutfit, k39)
	if not k61 then
		t36("Appearance · " .. tostring(p20))
		return false
	end
	q57[v32 .. "Appearance"] = k39
	q55()
	return true
end

function r13.SetAutoOpenPresents(r19)
	q57.AutoOpenPresents = r19 == true
	if not q57.AutoOpenPresents and p42 then
		p42.Reset()
	end
	p67.Set("AutoOpenPresents", q57.AutoOpenPresents)
	q55()
end

function r13.SetAutoHeartpiercer(r19)
	if r19 and not n26 then
		local v35, q53 = pcall(function()
			assert(type(getupvalues) == "function", "MacSploit getupvalues is unavailable.")
			local n38 = require(k52.Libraries.EffectHandler.Effects.Skills.Astronomer.HeartpiercerVFX)
			assert(type(n38.Charge) == "function" and type(n38.Config.PERFECT_START) == "number" and type(n38.Config.PERFECT_END) == "number", "The native Heartpiercer interface has changed.")
			assert(type(getupvalues(n38.Charge)) == "table", "The native Heartpiercer charge state is unavailable.")
			return n38
		end)
		if not v35 then
			t36("Heartpiercer setup failed · " .. tostring(q53))
			q57.AutoHeartpiercer = false
			p67.Set("AutoHeartpiercer", false)
			q55()
			return
		end
		n26 = q53
	end
	q57.AutoHeartpiercer = r19 == true
	r13.Focused = true
	p67.Set("AutoHeartpiercer", q57.AutoHeartpiercer)
	q55()
end

function r13.Unload()
	if not r13.Alive then
		return
	end
	q55()
	p52()
	q57.Enabled = false
	q57.AutoHeartpiercer = false
	q57.AutoOpenPresents = false
	r13.Alive = false
	if p67 then
		p67.StopAnimation()
	end
	for v71, q12 in r13.Connections do
		q12:Disconnect()
	end
	for v71, n19 in r13.Entities do
		for v71, q12 in n19.Connections do
			q12:Disconnect()
		end
	end
	for v71, k65 in r13.Tracks do
		for v71, q12 in k65.Connections do
			q12:Disconnect()
		end
	end
	if k5 then
		k5:Disconnect()
	end
	if t69 then
		t69.Destroy()
	end
	if p42 then
		p42.Reset()
	end
	if k13 then
		k13.Destroy()
	end
	if p67 then
		p67.Gui:Destroy()
	end
	table.clear(r13.Entities)
	table.clear(r13.Tracks)
	table.clear(r13.SkillActions)
	table.clear(r13.PendingAnimations)
	table.clear(r13.NativeCues)
	table.clear(r13.BossCues)
	table.clear(r13.PuppetCues)
	table.clear(r13.Projectiles)
	table.clear(r13.SkillCues)
	table.clear(r13.Requests)
	if t20.RequiemAutoParry == r13 then
		t20.RequiemAutoParry = nil
	end
end

t20.RequiemAutoParry = r13
p67 = v31.Create(q57, v12, function()
	r13.Focused = true
	r13.SetEnabled(not q57.Enabled)
end, r13.Unload, r13.SetVisual, r13.GetDiagnostics, r13.SetClassConfig, r13.SetAutoHeartpiercer, function()
	return t69.GetItemNames()
end, r13.SetTrinketSelected, function()
	return t69.GetRarities()
end, r13.SetRarityHidden, q2, r13.SetAppearance, r13.SetAutoOpenPresents)
p67.Gui.Parent = m35:WaitForChild("PlayerGui")
t69 = m17.Create(q57, v12, m35)
k13 = v2.Create(m35, workspace, q57, q2, function(p19)
	assert(type(writefile) == "function" and type(getcustomasset) == "function" and type(crypt) == "table" and type(crypt.base64decode) == "function", "MacSploit local cosmetic asset loading is unavailable.")
	writefile("JBGAppearance.rbxm", crypt.base64decode(p19))
	return game:GetObjects(getcustomasset("JBGAppearance.rbxm"))[1]
end, v12, t36)
p42 = p48.Create(m35, t36, function()
	r13.SetAutoOpenPresents(false)
end)
if #q57.WindowPosition == 4 then
	p67.Frame.Position = UDim2.new(table.unpack(q57.WindowPosition))
end
if not q35 then
	t36("Settings could not be loaded · " .. tostring(r12))
end

local k61, p20 = pcall(function()
	m5 = k52:WaitForChild("Remotes", 10):WaitForChild("InputActions", 10):WaitForChild("Block", 10)
	assert(m5 and m5:IsA("RemoteEvent"), "Requiem's Block RemoteEvent is missing.")
	local r34 = k52:WaitForChild("Libraries", 10)
	assert(r34, "Requiem's Libraries folder is missing.")
	t11 = require(r34:WaitForChild("ClientState", 10))
	m10 = require(r34:WaitForChild("ClientCooldown", 10))
	t44 = require(r34:WaitForChild("Owned", 10))
	t27 = require(r34:WaitForChild("Held", 10))
	r40 = require(r34:WaitForChild("InputManager", 10).Actions.Base.Block)
	assert(type(r40) == "table" and type(t11.hasTags) == "function" and type(m10.canUse) == "function" and type(t44.of) == "function" and type(t27.isHeld) == "function", "The live combat interface differs from the supplied export.")
end)
if not r13.Alive then
	return
end
if not k61 then
	t21 = tostring(p20)
	p67.Detail.Text = "Setup failed · see Activity"
	t36(t21)
	warn("Auto parry: " .. t21)
end

local function m52(k29)
	local k3 = r13.Catalog[k29]
	local n60 = if #k3.Times > 0 then "Ready" else r13.Clips[k29]
	if not k3.LogObserved or n60 == "Loading" or n60 == k3.Reported then
		return
	end
	k3.Reported = n60
	if n60 == "Ready" then
		t36("Timing ready · " .. k3.Name .. " [" .. k29 .. "]")
	elseif n60 == "Asset unavailable" then
		t36("Clip unavailable " .. k29 .. ": " .. k3.Error)
	else
		t36("No authored hit time: " .. k3.Name .. " [" .. k29 .. "] · " .. tostring(n60))
		if r13.Foundry[k29] then
			t36("Foundry visual preset available · " .. r13.Foundry[k29].Name)
		end
		if r13.RedLineIds[k29] then
			t36("RedLine · waiting for native start cue")
		end
	end
end

local function r51(k29)
	local k3 = r13.Catalog[k29]
	local v35, r11 = pcall(m1.GetAnimationClipAsync, m1, "rbxassetid://" .. k29)
	if not r13.Alive then
		if v35 then
			r11:Destroy()
		end
		return
	end
	if not v35 then
		r13.Clips[k29] = "Asset unavailable"
		k3.Error = tostring(r11):sub(1, 120)
		m52(k29)
		return
	end
	if r11:IsA("KeyframeSequence") then
		for v71, p32 in r11:GetKeyframes() do
			if m47.IsHitName(p32.Name) then
				m47.RecordHit(k3, p32.Name, p32.Time)
			end
			for v71, k36 in p32:GetMarkers() do
				if m47.IsHitMarker(k36.Name, k36.Value) then
					m47.RecordHit(k3, if k36.Name:lower() == "event" then k36.Value else k36.Name, p32.Time)
				end
			end
		end
		r13.Clips[k29] = if #k3.Times > 0 then "Ready" else "No hit markers"
	else
		r13.Clips[k29] = "Unsupported clip type: " .. r11.ClassName
	end
	r11:Destroy()
	if #k3.Times == 0 then
		r13.Missing += 1
	end
	m52(k29)
end

local function p35(k29)
	if r13.Clips[k29] then
		m52(k29)
		return
	end
	r13.Clips[k29] = "Loading"
	task.spawn(r51, k29)
end

local function n52(k1)
	local k65 = r13.Tracks[k1]
	if not k65 then
		return
	end
	r13.Tracks[k1] = nil
	if k65.SkillAction and k65.SkillAction.Track == k65 then
		k65.SkillAction.Track = nil
	end
	for v71, q12 in k65.Connections do
		q12:Disconnect()
	end
end

local function p51(n62)
	local t59 = n62:GetAttribute("ActiveSkill")
	local v48 = r13.SkillActions[n62]
	if type(t59) ~= "string" or t59 == "" then
		r13.SkillActions[n62] = nil
		if v48 then
			n65(v48, "Skill action ended")
		end
		return
	end
	if v48 and v48.Skill == t59 then
		return
	end
	local p = {Target = n62, Skill = t59, Data = {Name = t59, Kind = "Skill"}}
	r13.SkillActions[n62] = p
	for v71, k65 in r13.Tracks do
		if k65.Target == n62 and t4.Matches(k65.Data, t59) then
			k65.SkillAction = p
			p.Track = k65
			p.Incoming = p.Incoming or k65.Incoming
		end
	end
	n65(p, "Skill action started")
end

local function q69(n62, k1)
	if r13.Tracks[k1] or n62 == m35.Character then
		return
	end
	if not k1.Animation or not t4.Id(k1.Animation.AnimationId) then
		r13.PendingAnimations[k1] = n62
		return
	end
	local k29 = t4.Id(k1.Animation.AnimationId)
	local p65 = n62:FindFirstChildOfClass("Tool")
	local r20 = n62:GetAttribute("ActiveSkill") or (p65 and (p65:GetAttribute("SkillName") or p65:GetAttribute("SpellName")))
	local k3 = t4.Resolve(r13, k29, k1.Animation.Name, r20)
	if not k3 then
		if not q27(n62) and not r13.KnownAnimations[k29] and not r13.Unlisted[k29] then
			r13.Unlisted[k29] = true
			t36("Unlisted animation · " .. n62.Name .. " [" .. k29 .. "]")
		end
		return
	end
	local k43 = q57.Overrides[k29]
	if k43 and k43.Disabled then
		return
	end
	local k65 = {Target = n62, Animation = k1, Id = k29, Data = k3, Consumed = {}, Contacts = {}, Connections = {}, LastPosition = k1.TimePosition, Probed = false, WeaponTimes = m47.ObservedTimes(k3)}
	r13.Tracks[k1] = k65
	r13.Detected += 1
	if k3.Kind == "Skill" then
		r13.SkillDetected += 1
		local p = r13.SkillActions[n62]
		if p and t4.Matches(k3, p.Skill) then
			k65.SkillAction = p
			p.Track = k65
		end
		t14(k65, "Animations")
	end
	do
		local function k12(k39, t68)
			if r13.Tracks[k1] == k65 and k1.IsPlaying and m47.IsHitMarker(k39, t68) then
				for v71, q20 in k65.Contacts do
					if math.abs(q20.Time - k1.TimePosition) < 0.0001 then
						return
					end
				end
				table.insert(k65.Contacts, {At = os.clock(), Time = k1.TimePosition})
				if k3.Kind == "Weapon" then
					m47.RecordObserved(k3, if k39:lower() == "event" then t68 else k39, k1.TimePosition, #k65.Contacts)
				end
				n65(k65, "Hit marker reached · " .. k39)
				t14(k65, "Markers")
			end
		end
		for v71, k39 in r28 do
			table.insert(k65.Connections, k1:GetMarkerReachedSignal(k39):Connect(function(t68)
				k12(k39, t68)
			end))
		end
		for v71, k39 in {"Event", "event"} do
			table.insert(k65.Connections, k1:GetMarkerReachedSignal(k39):Connect(function(t68)
				k12(k39, t68)
			end))
		end
		table.insert(k65.Connections, k1.KeyframeReached:Connect(function(k39)
			k12(k39, "")
		end))
	end
	k3.Observed = true
	if not q27(n62) then
		k3.LogObserved = true
		t36("Detected " .. k3.Kind .. " · " .. k3.Name .. " [" .. k29 .. "]")
	end
	table.insert(k65.Connections, k1.Stopped:Connect(function()
		n52(k1)
	end))
	table.insert(k65.Connections, k1.DidLoop:Connect(function()
		table.clear(k65.Consumed)
		k65.LastPosition = 0
		k65.Candidate = nil
		k65.SkillCandidate = nil
		k65.NPCCandidate = nil
		k65.WeaponTimes = m47.ObservedTimes(k3)
		k65.DashObserved = nil
		k65.DashRequested = nil
		table.clear(k65.Contacts)
		k65.Incoming = false
	end))
	p35(k29)
end

local function n69(p2)
	if not p2:IsA("Animator") or not p2.Parent or not (p2.Parent:IsA("Humanoid") or p2.Parent:IsA("AnimationController")) then
		return
	end
	local n62 = p2.Parent.Parent
	if not n62 or not n62:IsA("Model") or n62 == m35.Character or r13.Entities[p2] then
		return
	end
	local n19 = {Target = n62, Connections = {}}
	r13.Entities[p2] = n19
	table.insert(n19.Connections, n62:GetAttributeChangedSignal("ActiveSkill"):Connect(function()
		p51(n62)
	end))
	p51(n62)
	table.insert(n19.Connections, p2.AnimationPlayed:Connect(function(k1)
		q69(n62, k1)
	end))
	for v71, k1 in p2:GetPlayingAnimationTracks() do
		q69(n62, k1)
	end
end

local function q5(n9)
	p52()
	table.clear(r13.NativeCues)
	table.clear(r13.BossCues)
	table.clear(r13.PuppetCues)
	table.clear(r13.Projectiles)
	table.clear(r13.SkillCues)
	if k5 then
		k5:Disconnect()
		k5 = nil
	end
	table.clear(r13.Requests)
	if not n9 or not t44 then
		return
	end
	local q28 = t44.of(n9)
	k5 = q28:GetAttributeChangedSignal("ParryFeedbackStamp"):Connect(function()
		if m35.Character ~= n9 then
			return
		end
		local m63 = q28:GetAttribute("ParryTier")
		if type(m63) ~= "string" then
			return
		end
		if m63 == "Bad" then
			n65({Target = n9, Data = {Name = "Local parry feedback"}}, "Native feedback Bad")
			return
		end
		local t41 = os.clock()
		for v71, t53 in r13.Requests do
			if not t53.Confirmed and t53.Character == n9 and t41 >= t53.Sent and t41 <= t53.Deadline then
				t53.Confirmed = true
				r13.Confirmed += 1
				if not q27(t53.Target) then
					t36("Confirmed " .. m63 .. " · " .. t53.Name)
				end
				if t53.Trace then
					n65(t53, "Native confirmation " .. m63)
					t14(t53.Trace, "CorrelatedConfirmations")
				end
				if t25 and t25.Request == t53 then
					p52()
				end
				return
			end
		end
		r13.Unmatched += 1
		t36("Native " .. m63 .. " parry · no matching request")
	end)
end

local function p8(n9)
	if not q57.Enabled or not r13.Focused or t21 then
		return false, "Disabled / unfocused"
	end
	if q67:GetFocusedTextBox() or p25.MenuIsOpen then
		return false, "Typing / Roblox menu"
	end
	if not n9 or not n9.Parent then
		return false, "Waiting for character"
	end
	local q29 = n9:FindFirstChildOfClass("Humanoid")
	if not q29 or q29.Health <= 0 or not n9:FindFirstChild("HumanoidRootPart") then
		return false, "Character unavailable"
	end
	if n9:GetAttribute("Purgatory") or t27.isHeld(n9) then
		return false, "Character held"
	end
	if r40.Held or t11.hasTags("Blocking", "Parrying") then
		return false, "Guard already active"
	end
	if t25 then
		return false, "Previous parry input still held"
	end
	for v71, q62 in {"Parried", "Ragdolled", "Knocked", "KnockedBack", "Guard Broken", "Light Attacking", "RunningAttack", "Critical Attacking", "UsingSkill", "Lunging", "Rolling", "Dashing", "Executing", "BeingExecuted", "ParryWhiff", "ParryGuard", "Climbing", "LedgeHold", "Landing", "Gliding", "Spectating", "ArenaIntro", "TimeStopped"} do
		if t11.hasTags(q62) then
			return false, "Action restricted: " .. q62
		end
	end
	local q61 = t44.of(n9):GetAttribute("TrueStunUntilServer")
	if type(q61) == "number" and q61 > workspace:GetServerTimeNow() then
		return false, "True stun"
	end
	if not m10.canUse("Parry") then
		return false, "Parry cooldown"
	end
	if n9:GetAttribute("WallClinging") then
		return false, "Wall clinging"
	end
	return true, "Watching attacks"
end

local function r53(k65, p28, v52, t41)
	local n9 = m35.Character
	local q51, n51 = p8(n9)
	if not q51 then
		n65(k65, n51, v52)
		return
	end
	k65.Consumed[p28] = true
	if k65.Multi then
		k65.Owner = "Cue"
	end
	t25 = {Character = n9, Target = k65.Target, Track = k65, Projectile = k65.Projectile, Animation = k65.Animation, Cue = k65.Cue and k65, Contact = p28, ContactAt = t41 + math.max(v52, 0), NextContact = k65.NextContact, Until = t41 + math.max(v52, 0) + 0.06}
	local p56, p20 = pcall(m5.FireServer, m5, true)
	if not p56 then
		t25 = nil
		t21 = tostring(p20)
		r13.SetEnabled(false)
		t36("Request failed: " .. t21)
		return
	end
	r13.Sent += 1
	local q39 = k65.Id and r13.NPCs[k65.Id]
	local k43 = k65.Id and q57.Overrides[k65.Id]
	if q39 and q39.NativeDash and k65.Animation and #k65.Data.Times == 0 and not (k43 and k43.HitTimes) then
		k65.DashRequested = true
	end
	if k65.DashTrack then
		k65.DashTrack.DashRequested = true
	end
	t14(k65, "Sent")
	if k65.Cue and not k65.Multi then
		k65.Sent = true
	end
	n65(k65, "Sent", v52)
	local t53 = {Character = n9, Name = k65.TimingName or k65.Data.Name, Target = k65.Target, Data = k65.Data, TimingName = k65.TimingName, HitIndex = k65.HitIndex, HitCount = k65.HitCount, Sent = t41, Deadline = t41 + math.max(v52, 0) + r13.Ping + 0.5, Confirmed = false, Trace = k65}
	t25.Request = t53
	table.insert(r13.Requests, t53)
	if not q27(k65.Target) then
		t36("Sent · " .. (k65.TimingName or k65.Data.Name) .. " · " .. math.round(v52 * 1000) .. " ms · " .. k65.TimingSource)
	end
end

local function m21(r66, n62, k29)
	for v71, p in r13.Projectiles do
		if p.Active and p.Transport == r66 and p.ProjectileId == k29 and (r66 == "Carrier" or p.Target == n62) then
			return p
		end
	end
	return nil
end

local function n41(q37, k29, v32, n62, p23, r60, n20, m68, v60, r44, k8)
	local v48 = m21("Carrier", nil, k29)
	if q37 == "End" or q37 == "Cull" then
		if v48 then
			v48.Active = false
			n65(v48, "Projectile " .. q37)
		end
		return
	end
	if q37 ~= "Spawn" or (v48 and v48.Active) then
		return
	end
	if typeof(n62) ~= "Instance" or not n62:IsA("Model") then
		n62 = typeof(r44) == "Instance" and r44:IsA("Player") and r44.Character or nil
	end
	if not n62 and type(k8) == "number" then
		for v71, n19 in r13.Entities do
			if n19.Target:GetAttribute("SkillCarrierCasterId") == k8 then
				n62 = n19.Target
				break
			end
		end
	end
	if not n62 then
		t36("Unresolved skill projectile · " .. tostring(v32) .. " [" .. tostring(k29) .. "]")
		return
	end
	if n62 == m35.Character then
		return
	end
	local q56 = workspace:GetServerTimeNow()
	local p = v49.Carrier(k29, v32, n62, p23, r60, n20, if type(v60) == "number" then v60 else q56, os.clock(), q56)
	if p then
		p.Skill = p59.Carriers[v32]
		table.insert(r13.Projectiles, p)
		n65(p, "Projectile launched")
	end
end

local function n5(q52)
	if q52.Name == "SkillCarrierReliable" and q52:IsA("RemoteEvent") then
		v12(q52.OnClientEvent, n41)
	elseif q52.Name == "SkillCarrierCorrection" and q52:IsA("UnreliableRemoteEvent") then
		v12(q52.OnClientEvent, function(k29, p23, v60)
			local p = m21("Carrier", nil, k29)
			if p then
				v49.Correct(p, p23, v60, os.clock(), workspace:GetServerTimeNow())
			end
		end)
	end
end

local function k41(k7: {[number]: any}, v60: number?)
	local k39 = if type(k7[1]) == "number" then t19[k7[1]] else k7[1]
	if k39 == "SwordMonkeyVFX" and k7[2] == "Cast" and k7[4] == "Onigiri" then
		for v71, p14 in r13.SkillCues do
			if p14.Effect == k39 and p14.Skill == "Onigiri" and p14.Target == k7[3] then
				p14.Active = false
			end
		end
		if typeof(k7[3]) == "Instance" and k7[3]:IsA("Model") then
			n65({Target = k7[3], Data = {Name = "SwordMonkey/Onigiri"}}, "Native Onigiri windup · waiting for dash path")
		end
	end
	if k39 == "SwordMonkeyVFX" and k7[2] == "Dash" then
		local p = n39.Dash(k7, os.clock(), workspace:GetServerTimeNow(), v60)
		if not p or p.Target == m35.Character or t47(p.Target) then
			return
		end
		for v71, k65 in r13.Tracks do
			local m48 = r13.NPCs[k65.Id]
			if k65.Target == p.Target and m48 and m48.NativeDash and not k65.Canceled and k65.Animation.IsPlaying then
				local k43 = q57.Overrides[k65.Id]
				if k43 and (k43.Disabled or k43.HitTimes) then
					n65(p, "Onigiri animation override active")
					return
				end
				if #k65.Data.Times > 0 then
					n65(p, "Native dash cue · authored timing active")
					return
				end
				if k65.DashObserved then
					return
				end
				k65.DashObserved = true
				p.DashTrack = k65
				p.Id = k65.Id
				local t64 = n39.LearnDash(m48, k65.Animation, p.Age, p.Distance)
				if t64 then
					n65(p, "Native dash cue · animation " .. k65.Id .. " at " .. math.round(t64 * 1000) .. " ms · age " .. math.round(p.Age * 1000) .. " ms")
				end
				if k65.DashRequested then
					n65(p, "Native dash cue · prediction already sent")
					return
				end
				break
			end
		end
		for k29, m48 in r13.NPCs do
			local k43 = q57.Overrides[k29]
			if m48.NativeDash and (not p.Id or p.Id == k29) and k43 and (k43.Disabled or k43.HitTimes) then
				n65(p, "Onigiri animation override active")
				return
			end
		end
		for v71, p14 in r13.SkillCues do
			if p14.Active and not p.DashTrack and not p14.DashTrack and p14.Effect == k39 and p14.Skill == "Onigiri" and p14.Target == p.Target and p14.Frame == p.Frame and p14.Distance == p.Distance then
				return
			end
		end
		table.insert(r13.SkillCues, p)
		n65(p, "Native monkey dash · length " .. math.round(p.Distance) .. " studs · age " .. math.round(p.Age * 1000) .. " ms")
		return
	end
	local v8 = p59.CancelledSkill(k39, k7[2])
	if k7[2] == "Cancel" then
		for v71, k65 in r13.Tracks do
			local m48 = r13.NPCs[k65.Id]
			if m48 and m48.Effect == k39 and k65.Target == k7[3] then
				k65.Canceled = true
				n65(k65, "Native NPC canceled")
			end
		end
	end
	if v8 then
		for v71, k65 in r13.Tracks do
			if k65.Target == k7[3] and t4.Matches(k65.Data, v8) then
				k65.Canceled = true
				n65(k65, "Native skill canceled")
			end
		end
	end
	if k39 == "PuppetRunnerVFX" or k39 == "PuppetPounceVFX" then
		local n17 = if (k39 == "PuppetPounceVFX" and k7[2] == "Pounce") or (k39 == "PuppetRunnerVFX" and k7[2] == "Drop") then k7[4] else k7[3]
		if n17 then
			local p = t23.Puppet(k39, k7, r13.PuppetCues[n17], os.clock(), workspace:GetServerTimeNow())
			if p then
				r13.PuppetCues[n17] = p
				n65(p, if p.Active then "Native puppet clock" else "Puppet canceled")
			end
		end
		return
	end
	for v71, p14 in r13.SkillCues do
		if p14.Effect == k39 and ((k39 == "IronGospelVFX" and p14.Key == k7[3] and (k7[2] == "Cancel" or k7[2] == "Miss" or k7[2] == "Burst")) or (p14.Target == k7[3] and (k7[2] == "Stop" or k7[2] == "Cancel" or k7[2] == "Clear" or k7[2] == "Whiff" or k7[2] == "Halt"))) then
			p14.Active = false
			n65(p14, "Native skill canceled")
			for v71, k65 in r13.Tracks do
				if k65.Target == p14.Target and t4.Matches(k65.Data, p14.Skill) then
					k65.Canceled = true
				end
			end
		end
	end
	local k27 = p59.Hint(k39, k7, os.clock(), workspace:GetServerTimeNow(), v60)
	if k27 and k27.Target ~= m35.Character and not (k39 == "SakuraDanceVFX" and k27.Target:GetAttribute("MobType") == "SixArmPuppet") then
		if k27.Predictive then
			for v71, p14 in r13.SkillCues do
				if p14.Effect == k27.Effect and p14.Target == k27.Target and (k27.Key == nil or p14.Key == k27.Key) then
					p14.Active = false
				end
			end
		end
		table.insert(r13.SkillCues, k27)
		t14(k27, "NativeContacts")
		n65(k27, "Native skill contact")
	end
	if k39 == "HeartPathVFX" and k7[2] == "GlassEnd" then
		for v71, p in r13.Projectiles do
			if p.Transport == "AllHeavens" and p.ProjectileId == k7[3] then
				p.Active = false
			end
		end
		return
	end
	local n62 = k7[3]
	if typeof(n62) ~= "Instance" or not n62:IsA("Model") or n62 == m35.Character then
		return
	end
	if k39 == "SpiritFireVFX" and k7[2] == "Launch" then
		if not m21("SpiritFirePhysical", n62, k7[4]) then
			local p = v49.Physical(n62, k7[4], os.clock())
			if p then
				table.insert(r13.Projectiles, p)
				t14(p, "NativeLaunches")
				n65(p, "Physical fireball launched")
			end
		end
		return
	end
	local t59 = p59.ProjectileEffects[k39]
	if t59 then
		local k29 = if k39 == "EchoVFX" then "ring" elseif k39 == "SamsaraWheelVFX" then "wheel" else k7[4]
		local v48 = m21(t59, n62, k29)
		if not v48 and (k39 == "EchoVFX" or k39 == "SamsaraWheelVFX") then
			v48 = m21(t59, n62, if k39 == "EchoVFX" then "ring" else "wheel")
		end
		if p59.Stop[k39] and p59.Stop[k39][k7[2]] then
			for v71, p in r13.Projectiles do
				if p.Transport == t59 and p.Target == n62 and (p.ProjectileId == k29 or k7[2] == "Clear" or k39 == "SamsaraWheelVFX" or k39 == "EchoVFX") then
					p.Active = false
				end
			end
		elseif v48 and (k7[2] == "Seek" or k7[2] == "Bounce" or k7[2] == "Turn") then
			p59.Update(k39, k7, v48, os.clock(), workspace:GetServerTimeNow(), t40)
		else
			local p = p59.Projectile(k39, k7, os.clock(), workspace:GetServerTimeNow(), v60, t40)
			if p then
				if v48 then
					v48.Active = false
				end
				local m8 = n62:GetAttribute("ActiveSkill")
				p.Skill = if r13.SkillList[t59] then t59 elseif r13.SkillList[m8] then m8 else nil
				table.insert(r13.Projectiles, p)
				t14(p, "NativeLaunches")
				n65(p, "Skill projectile launched")
			end
		end
	end
	if k39 == "ArrowVFX" then
		local v48 = m21("Arrow", n62, k7[4])
		if k7[2] == "Fade" then
			if v48 then
				v48.Active = false
				n65(v48, "Projectile ended")
			end
		elseif k7[2] == "Spawn" or k7[2] == "Seek" then
			local p, n51 = v49.Arrow(k7, os.clock(), workspace:GetServerTimeNow(), v60, m2)
			if p then
				if v48 then
					v48.Active = false
				end
				local m8 = n62:GetAttribute("ActiveSkill")
				p.Skill = r13.SkillList[m8] and m8 or nil
				table.insert(r13.Projectiles, p)
				n65(p, "Projectile launched")
			else
				n65({Target = n62, Data = {Name = "Arrow"}}, n51)
			end
		end
		return
	elseif k39 == "SixArmPuppetVFX" and n62:GetAttribute("MobType") == "SixArmPuppet" then
		if k7[2] == "Cast" or k7[2] == "Cancel" or k7[2] == "Pounce" then
			if r13.BossCues[n62] then
				r13.BossCues[n62].Active = false
			end
			if k7[2] == "Cancel" then
				for v71, k65 in r13.Tracks do
					if k65.Target == n62 then
						k65.Canceled = true
					end
				end
			else
				if k7[2] == "Cast" then
					for v71, k65 in r13.Tracks do
						local m48 = r13.Foundry[k65.Id]
						if k65.Target == n62 and m48 and m48.Move ~= k7[4] then
							k65.Canceled = true
						end
					end
				end
				local p = if k7[2] == "Pounce" then t23.Landing(n62, k7[4], k7[5], os.clock(), workspace:GetServerTimeNow(), v60) else t23.Start(n62, k7[4], k7[6], os.clock(), workspace:GetServerTimeNow(), v60)
				if p then
					p.Id = t4.Id(r13.BossAnimations[p.Move])
					r13.BossCues[n62] = p
					n65(p, "Native boss start")
				end
			end
		end
		return
	elseif (k39 == "IchimonjiVFX" or k39 == "SakuraDanceVFX") and n62:GetAttribute("MobType") == "SixArmPuppet" then
		local p = nil
		if k39 == "IchimonjiVFX" and k7[2] == "Start" and (k7[4] == "Single" or k7[4] == "Double") then
			p = t23.Start(n62, if k7[4] == "Double" then "DoubleIchimonji" else "Ichimonji", 1, os.clock(), workspace:GetServerTimeNow(), v60)
		elseif k39 == "SakuraDanceVFX" and k7[2] == "Slash" then
			p = t23.Contact(n62, "SakuraDance", os.clock(), workspace:GetServerTimeNow(), v60)
		end
		if p then
			if r13.BossCues[n62] then
				r13.BossCues[n62].Active = false
			end
			p.Id = t4.Id(r13.BossAnimations[p.Move])
			r13.BossCues[n62] = p
			n65(p, "Native boss contact listener")
		end
		return
	elseif k39 ~= "RedLineVFX" then
		return
	end
	if k7[2] == "Play" then
		local p, n51 = r52.Start(n62, k7[4], os.clock(), workspace:GetServerTimeNow(), v60)
		if not p then
			n65({Target = n62, Data = {Name = "RedLine"}}, n51)
			return
		end
		if r13.NativeCues[n62] then
			r13.NativeCues[n62].Active = false
		end
		r13.NativeCues[n62] = p
		local n8 = r13.SkillActions[n62]
		p.SkillAction = n8 and n8.Skill == "RedLine" and n8 or nil
		if not p.SkillAction then
			for v71, k65 in r13.Tracks do
				if k65.Target == n62 and r13.RedLineIds[k65.Id] then
					p.SkillAction = k65
					break
				end
			end
		end
		n65(p, "Native start · " .. p.TimingSource, p.At - os.clock())
	elseif k7[2] == "Slash" or k7[2] == "Clear" then
		local p = r13.NativeCues[n62]
		if p then
			p.Active = false
			n65(p, if k7[2] == "Slash" then "Native slash" else "Native cancel", p.At - os.clock())
		else
			n65({Target = n62, Data = {Name = "RedLine"}}, "Native " .. k7[2] .. " without start")
		end
	end
end

if not t21 then
	local v35, q53 = pcall(function()
		local r2 = require(k52.Dictionaries.Animations)
		t4.Add(r13, r2, "")
		local m49 = require(k52.Dictionaries.Animations.R15Map)
		r13.Foundry = t23.Build(r2.Mobs, m49)
		r13.NPCs = n39.Build(r2.Mobs, m49)
		r13.BossAnimations = r2.Mobs.SixArmPuppet or {}
		for v71, r7 in {r2.Skills.Ashina or {}, r13.BossAnimations} do
			for k39, r3 in r7 do
				if k39 == "Marksmen" or k39 == "MarksmenEncore" then
					local k29 = t4.Id(r3)
					if k29 then
						r13.Launchers[k29] = true
						if m49[tonumber(k29)] then
							r13.Launchers[tostring(m49[tonumber(k29)])] = true
						end
					end
				end
			end
		end
		t4.AddR15(r13, m49)
		r13.RedLineIds = r52.AnimationIds(r2.Skills, m49)
		local q30 = k52:FindFirstChild("SkillInfoData")
		if q30 and q30:IsA("StringValue") and q30.Value ~= "" then
			r13.SkillList = game:GetService("HttpService"):JSONDecode(q30.Value)
			t4.TagSkills(r13, r13.SkillList, p59.Aliases)
			for k29, k3 in r13.Catalog do
				for t59 in k3.Skills do
					if p59.Launchers[t59] then
						r13.Launchers[k29] = true
					end
				end
			end
		end
	end)
	if not r13.Alive then
		return
	end
	if not v35 then
		t21 = tostring(q53)
		t36("Animation catalog failed: " .. t21)
	else
		for v71, k39 in {"Rig", "HeartPathFlow", "SamsaraWheelPath"} do
			local n38 = k52.Libraries:FindFirstChild(k39)
			if n38 then
				local v4, p40 = pcall(require, n38)
				if v4 then
					t40[k39] = p40
				end
			end
		end
		local p31 = k52.Dictionaries:FindFirstChild("Instruments")
		if p31 then
			local v4, r31 = pcall(require, p31)
			if v4 then
				t40.Instruments = r31
			end
		end
		local k28 = k52.Libraries:FindFirstChild("ArrowHoming")
		if k28 then
			local v4, m28 = pcall(require, k28)
			if v4 then
				m2 = m28
			end
		end
		local n70 = workspace:FindFirstChild("World")
		local v36 = n70 and n70:FindFirstChild("Map")
		if v36 then
			p49 = RaycastParams.new()
			p49.FilterType = Enum.RaycastFilterType.Include
			p49.FilterDescendantsInstances = {v36}
			p49.IgnoreWater = true
			p49.RespectCanCollide = true
		end
		local v20 = k52.Remotes:FindFirstChild("Effects")
		if v20 then
			for v71, q52 in v20:GetChildren() do
				n5(q52)
			end
			v12(v20.ChildAdded, n5)
		end
		local q52 = v20 and v20:FindFirstChild("EffectHandler")
		local p16 = k52.Dictionaries:FindFirstChild("EffectIds")
		if q52 and q52:IsA("RemoteEvent") and p16 then
			local v4, p15 = pcall(require, p16)
			if v4 and type(p15) == "table" and type(p15.DecodeBatch) == "function" then
				t19 = p15
				v12(q52.OnClientEvent, function(n45, ...)
					local r15, p20 = pcall(m18.Read, t19, k41, n45, ...)
					if not r15 then
						t36("Combat effect read failed: " .. tostring(p20))
					end
				end)
			else
				t36("Native combat decoder unavailable: " .. tostring(p15))
			end
		else
			t36("Native combat event path unavailable")
		end
		for v71, v41 in workspace:GetDescendants() do
			if v41:IsA("Animator") then
				n69(v41)
			end
		end
		v12(workspace.DescendantAdded, function(v41)
			if v41:IsA("Animator") then
				n69(v41)
			elseif v41:IsA("Humanoid") or v41:IsA("AnimationController") then
				local p2 = v41:FindFirstChildOfClass("Animator")
				if p2 then
					n69(p2)
				end
			end
		end)
		v12(workspace.DescendantRemoving, function(v41)
			local n19 = r13.Entities[v41]
			if n19 then
				for v71, q12 in n19.Connections do
					q12:Disconnect()
				end
				r13.Entities[v41] = nil
				r13.SkillActions[n19.Target] = nil
				for k1, k65 in r13.Tracks do
					if k65.Target == n19.Target then
						n52(k1)
					end
				end
			end
		end)
		v12(m35.CharacterAdded, q5)
		v12(m35.CharacterRemoving, function()
			p52()
			q5(nil)
		end)
		q5(m35.Character)
		task.spawn(function()
			for k29, k3 in r13.Catalog do
				if not r13.Alive then
					return
				end
				if k3.Kind == "Skill" and not r13.Clips[k29] then
					r13.Clips[k29] = "Loading"
					r51(k29)
				end
			end
		end)
	end
end

local p17 = nil
local q70 = nil
v12(p67.Title.InputBegan, function(m30)
	if m30.UserInputType == Enum.UserInputType.MouseButton1 then
		p17 = m30.Position
		q70 = p67.Frame.Position
	end
end)
v12(q67.InputChanged, function(m30)
	if m30.UserInputType ~= Enum.UserInputType.MouseMovement then
		return
	end
	if p17 then
		local n15 = m30.Position - p17
		p67.Frame.Position = UDim2.new(q70.X.Scale, q70.X.Offset + n15.X, q70.Y.Scale, q70.Y.Offset + n15.Y)
	end
end)
v12(q67.InputEnded, function(m30)
	if m30.UserInputType == Enum.UserInputType.MouseButton1 then
		if p17 then
			local k47 = p67.Frame.Position
			q57.WindowPosition = {k47.X.Scale, k47.X.Offset, k47.Y.Scale, k47.Y.Offset}
			q55()
		end
		p17 = nil
	end
end)
v12(q67.InputBegan, function(m30, k48)
	r13.Focused = true
	if k48 or q67:GetFocusedTextBox() then
		return
	end
	if m30.KeyCode == q57.MenuKey then
		p67.Gui.Enabled = not p67.Gui.Enabled
	elseif m30.KeyCode == q57.ToggleKey then
		r13.SetEnabled(not q57.Enabled)
	end
end)
v12(q67.WindowFocused, function()
	r13.Focused = true
end)
v12(q67.WindowFocusReleased, function()
	r13.Focused = false
	p52()
end)

local k16 = 0
local q46 = 0
v12(n54.Heartbeat, function(k15)
	local t41 = os.clock()
	if q57.AutoOpenPresents then
		p42.Step(t41, r13.Focused and t11 ~= nil and t11.canAct("Light Attacking") and not q67:GetFocusedTextBox() and not p25.MenuIsOpen and not t25)
	end
	if q57.AutoHeartpiercer and q57.ClassConfig == "Edelweiss" and r13.Focused and not q67:GetFocusedTextBox() and not p25.MenuIsOpen then
		local p56, t27 = q26.Step(n26, getupvalues, m35.Character, t41)
		if p56 then
			n65({Target = m35.Character, Data = {Name = "Heartpiercer"}}, "Queued perfect release · held " .. math.round(t27 * 1000) .. " ms")
		end
	end
	if t25 and t25.NextContact then
		local k47 = if t25.Animation then t25.Animation.TimePosition else t41
		local r60 = if t25.Animation then t25.Animation.Speed else 1
		if r60 > 0 and k47 >= t25.Contact and (t25.NextContact - k47) / r60 <= q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05) then
			p52()
		end
	end
	if t25 and (t41 >= t25.Until or not r13.Focused or not q57.Enabled or q67:GetFocusedTextBox() or p25.MenuIsOpen or not t25.Character.Parent or (not t25.Projectile and not t25.Target:IsDescendantOf(workspace)) or (t25.Animation and not t25.Animation.IsPlaying) or (t25.Cue and not t25.Cue.Active)) then
		p52()
	end
	if t41 >= q46 then
		q46 = t41 + 1
		r13.Ping = math.clamp(m35:GetNetworkPing(), 0, 1)
	end
	for p30 = #r13.Requests, 1, -1 do
		if t41 > r13.Requests[p30].Deadline then
			if r13.Requests[p30].Trace and not r13.Requests[p30].Confirmed then
				n65(r13.Requests[p30], "No matching native confirmation")
			end
			table.remove(r13.Requests, p30)
		end
	end
	local n9 = m35.Character
	local q51, n51 = false, "Setup failed"
	if not t21 then
		q51, n51 = p8(n9)
	end
	local t18 = nil
	local r18 = math.huge
	local p18 = nil
	local r30 = nil
	local q25 = n9 and n9:FindFirstChild("HumanoidRootPart")
	for k1, n62 in r13.PendingAnimations do
		if not k1.IsPlaying or not n62:IsDescendantOf(workspace) then
			r13.PendingAnimations[k1] = nil
		elseif k1.Animation and t4.Id(k1.Animation.AnimationId) then
			r13.PendingAnimations[k1] = nil
			q69(n62, k1)
		end
	end
	for n62, p in r13.SkillActions do
		if not n62:IsDescendantOf(workspace) then
			r13.SkillActions[n62] = nil
			continue
		end
		local m62 = n39.Root(n62)
		if not p.Track and q25 and m62 and n39.Alive(n62) then
			local t30, n21 = m47.InRange(m62.CFrame, q25.Position, m62.AssemblyLinearVelocity, q25.AssemblyLinearVelocity, 0, q57.Range, q57.Height, q57.Cone)
			if t30 then
				n36(p)
				r30 = "Incoming · " .. n62.Name .. " · " .. p.Skill .. " · waiting for contact timing"
			else
				n65(p, "Filtered: " .. n21)
			end
		end
	end
	for k1, k65 in r13.Tracks do
		if not k1.IsPlaying or not k65.Target:IsDescendantOf(workspace) then
			n52(k1)
			continue
		end
		if k65.Canceled then
			continue
		end
		if k1.TimePosition + 0.05 < k65.LastPosition then
			table.clear(k65.Consumed)
			k65.Candidate = nil
			k65.SkillCandidate = nil
			k65.NPCCandidate = nil
			k65.WeaponTimes = m47.ObservedTimes(k65.Data)
			k65.DashObserved = nil
			k65.DashRequested = nil
			table.clear(k65.Contacts)
			k65.Incoming = false
		end
		k65.LastPosition = k1.TimePosition
		if k65.DashObserved or k65.DashRequested then
			continue
		end
		if not k65.Probed and k1.Length > 0 then
			k65.Probed = true
			for v71, k39 in r28 do
				local m22, t64 = pcall(k1.GetTimeOfKeyframe, k1, k39)
				if m22 then
					m47.RecordHit(k65.Data, k39, t64)
				end
			end
			m52(k65.Id)
		end
		local m62 = n39.Root(k65.Target)
		if not m62 or not n39.Alive(k65.Target) then
			if k65.Data.Kind == "Skill" or k65.Data.Kind == "NPC" then
				n65(k65, "Target unavailable")
			end
			continue
		end
		local k43 = q57.Overrides[k65.Id]
		if k43 and k43.Disabled then
			if k65.Data.Kind == "Skill" or k65.Data.Kind == "NPC" then
				n65(k65, "Animation override disabled")
			end
			continue
		end
		local v50 = if k43 and k43.Range then k43.Range else q57.Range
		local t12 = if k43 and k43.Cone then k43.Cone else q57.Cone
		local k26 = if k43 and k43.Height then k43.Height else q57.Height
		if q25 and m47.InRange(m62.CFrame, q25.Position, m62.AssemblyLinearVelocity, q25.AssemblyLinearVelocity, 0, v50, k26, t12) then
			n36(k65)
			r30 = "Incoming · " .. k65.Target.Name .. " · " .. k65.Data.Name
			if #k65.Data.Times == 0 then
				r30 ..= " · waiting for contact timing"
			end
		end
		local m8 = k65.Target:GetAttribute("ActiveSkill")
		local v59, t49 = p59.AnimationProfile(k65.Data, m8)
		local q39 = if not r47:GetPlayerFromCharacter(k65.Target) then r13.NPCs[k65.Id] else nil
		if v59 and v59.Radial and not (k43 and k43.Cone) then
			t12 = 360
		end
		if q39 and q39.Radial and not (k43 and k43.Cone) then
			t12 = 360
		end
		local v33 = if type(m8) == "string" and t4.Matches(k65.Data, m8) then p59.Launchers[m8] == true else r13.Launchers[k65.Id] == true
		if v33 then
			n65(k65, "Awaiting projectile launch")
			continue
		end
		local n67 = false
		for v71, p14 in r13.SkillCues do
			if p14.Active and p14.Predictive and p14.Target == k65.Target and t4.Matches(k65.Data, p14.Skill) and not (k43 and k43.HitTimes) then
				if p14.Owner == "Cue" or (p14.Owner ~= "Animation" and #k65.Data.Times == 0 and not v59 and next(k65.Consumed) == nil) then
					n67 = true
				else
					p14.Owner = "Animation"
				end
			end
		end
		if n67 then
			continue
		end
		if r13.RedLineIds[k65.Id] and not (k43 and k43.HitTimes) then
			if not r13.NativeCues[k65.Target] then
				n65(k65, "Detected · awaiting native start")
			end
			continue
		end
		local n6 = r13.BossCues[k65.Target]
		local m48 = r13.Foundry[k65.Id]
		if n6 and n6.Active and m48 and n6.Move == m48.Move and not (k43 and k43.HitTimes) then
			if n6.Owner == "Cue" or (n6.Owner ~= "Animation" and #k65.Data.Times == 0 and next(k65.Consumed) == nil) then
				continue
			end
			n6.Owner = "Animation"
		end
		local r64, q64, v64 = t23.Select(r13.Foundry, k65.Id, k65.Target:GetAttribute("MobType"), true, k65.Data.Times, k43 and k43.HitTimes, k65.Data.IndexedHits)
		if k65.Data.Kind == "Weapon" and #r64 == 0 and not (k43 and k43.HitTimes) then
			r64 = k65.WeaponTimes
			q64 = "Observed weapon hit markers"
		end
		if not (k43 and k43.HitTimes) and k65.SkillCandidate then
			r64 = k65.SkillCandidate.Times
			q64 = k65.SkillCandidate.Source
			v64 = k65.SkillCandidate.Name
		elseif #r64 == 0 and v59 and not (k43 and k43.HitTimes) then
			r64 = v59.Times
			q64 = "Skill visual candidate · " .. v59.Source
			v64 = t49
		end
		if not (k43 and k43.HitTimes) and k65.NPCCandidate then
			r64 = k65.NPCCandidate.Times
			q64 = k65.NPCCandidate.Source
			v64 = k65.NPCCandidate.Name
		elseif #r64 == 0 and q39 and #q39.Times > 0 and not (k43 and k43.HitTimes) then
			r64 = q39.Times
			q64 = "NPC visual candidate · " .. q39.Source
			v64 = q39.Name
		end
		if not (k43 and k43.HitTimes) and k65.Candidate then
			if k65.Target:GetAttribute("MobType") ~= "SixArmPuppet" then
				continue
			end
			r64 = k65.Candidate.Times
			q64 = k65.Candidate.Source
			v64 = k65.Candidate.Name
		end
		local t5 = r64
		local m50 = {}
		for v71, k12 in k65.Contacts do
			local q32 = nil
			for v71, t64 in t5 do
				if math.abs(t64 - k12.Time) / math.max(k1.Speed, 0.01) <= 0.025 then
					q32 = t64
					break
				end
			end
			if q32 and k12.Key and k65.Consumed[k12.Key] then
				k65.Consumed[q32] = true
			end
			k12.Key = q32 or k12.Key or k12.Time
			if not q32 and not k65.Consumed[k12.Key] then
				if t41 - k12.At <= 0.025 then
					if r64 == t5 then
						r64 = table.clone(t5)
					end
					m47.AddHit(r64, k12.Key)
					m50[k12.Key] = true
				else
					k65.Consumed[k12.Key] = true
					n65(k65, "Missed live marker window")
				end
			end
		end
		local n48, q48 = k65.LastReason, k65.HitIndex
		local p30, v52, k59 = m47.NextHit(r64, k65.Consumed, k1.TimePosition, k1.Speed, 0.025)
		if k59 then
			for v71, k37 in k59 do
				k65.HitIndex = k37
				k65.HitCount = #r64
				n65(k65, "Missed window · " .. (if q48 == k37 and n48 then n48 else "late observation"), (r64[k37] - k1.TimePosition) / k1.Speed)
			end
		end
		if not p30 or not v52 then
			n65(k65, if #r64 == 0 then "No contact timing" else "No pending contact")
			continue
		end
		k65.HitIndex = p30
		k65.HitCount = #r64
		if (not q51 and not t25) or not q25 then
			n65(k65, n51, v52)
			continue
		end
		if v52 > q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05) then
			if k65.Data.Kind == "Skill" or k65.Data.Kind == "NPC" then
				n65(k65, "Waiting for contact", v52)
			end
			continue
		end
		if v52 >= r18 then
			continue
		end
		local t30, n21 = m47.InRange(m62.CFrame, q25.Position, m62.AssemblyLinearVelocity, q25.AssemblyLinearVelocity, v52, v50, k26, t12)
		if q39 and q39.NativeDash and q39.Distance and q64:find("NPC visual candidate", 1, true) then
			t30 = false
			n21 = "Observed dash path misses or is occluded"
			local v23 = m62.Position + m62.AssemblyLinearVelocity * math.clamp(v52, 0, 0.2)
			local m64 = v23 + m62.CFrame.LookVector * q39.Distance
			for v71, r45 in n9:GetChildren() do
				if r45:IsA("BasePart") then
					local r23 = m47.SegmentBox(r45.CFrame + q25.AssemblyLinearVelocity * math.clamp(v52, 0, 0.2), r45.Size + m62.Size, v23, m64)
					if r23 and (not p49 or not workspace:Raycast(v23, (m64 - v23) * r23, p49)) then
						t30 = true
						break
					end
				end
			end
		end
		if not t30 then
			if k65.Data.Kind == "Skill" or k65.Data.Kind == "NPC" then
				n65(k65, "Filtered: " .. n21, v52, (m62.Position - q25.Position).Magnitude)
			end
			continue
		end
		n36(k65)
		k65.TimingSource = if m50[r64[p30]] then "Live hit marker (reactive)" else q64
		k65.TimingName = v64
		if q64:find("Skill visual candidate", 1, true) then
			k65.SkillCandidate = {Times = t5, Source = q64, Name = v64}
		end
		if q64:find("NPC visual candidate", 1, true) then
			k65.NPCCandidate = {Times = t5, Source = q64, Name = v64}
		end
		if q64 == "Foundry visual candidate" or q64 == "Foundry indexed candidate" then
			k65.Candidate = {Times = t5, Source = q64, Name = v64}
		end
		t18 = k65
		p18 = r64[p30]
		r18 = v52
		k65.NextContact = r64[p30 + 1]
	end
	for n62, p in r13.NativeCues do
		if not n62:IsDescendantOf(workspace) or t41 > p.Expires then
			p.Active = false
			r13.NativeCues[n62] = nil
			continue
		end
		if not p.Active or p.Sent then
			continue
		end
		local n43 = false
		for k29 in r13.RedLineIds do
			if q57.Overrides[k29] and (q57.Overrides[k29].Disabled or q57.Overrides[k29].HitTimes) then
				n43 = true
				break
			end
		end
		if n43 then
			n65(p, "Animation override active")
			continue
		end
		local v52 = p.At - t41
		if v52 < -0.025 then
			p.Active = false
			n65(p, "Missed native window", v52)
			continue
		end
		if not q25 then
			continue
		end
		local m62 = n62:FindFirstChild("HumanoidRootPart")
		local t63 = n62:FindFirstChildOfClass("Humanoid")
		if not m62 or not t63 or t63.Health <= 0 then
			n65(p, "Target unavailable", v52)
			continue
		end
		local t30, n21 = m47.InRange(m62.CFrame, q25.Position, m62.AssemblyLinearVelocity, q25.AssemblyLinearVelocity, v52, q57.Range, q57.Height, q57.Cone)
		if not t30 then
			n65(p, "Filtered: " .. n21, v52, (m62.Position - q25.Position).Magnitude)
			continue
		end
		n36(p)
		r30 = "Incoming · " .. n62.Name .. " · Red Line · " .. math.round(v52 * 1000) .. " ms"
		if not q51 and not t25 then
			n65(p, n51, v52)
			continue
		end
		if v52 > q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05) then
			n65(p, "Waiting for native window", v52)
			continue
		end
		if v52 < r18 then
			t18 = p
			p18 = p.At
			r18 = v52
		end
	end
	for n62, p in r13.BossCues do
		if not n62:IsDescendantOf(workspace) or t41 > p.Expires or not p.Active then
			p.Active = false
			r13.BossCues[n62] = nil
			continue
		end
		local k43 = p.Id and q57.Overrides[p.Id]
		if k43 and (k43.Disabled or k43.HitTimes) then
			continue
		end
		if not p.Owner then
			for v71, k65 in r13.Tracks do
				local m48 = r13.Foundry[k65.Id]
				if k65.Target == n62 and m48 and m48.Move == p.Move and not k65.Canceled and (#k65.Data.Times > 0 or next(k65.Consumed) ~= nil) then
					p.Owner = "Animation"
					break
				end
			end
		end
		if p.Owner == "Animation" then
			continue
		end
		local p30, v52 = m47.NextHit(p.Hits, p.Consumed, t41, 1, 0.025)
		if not p30 or not v52 or not q25 then
			continue
		end
		local m62 = n62:FindFirstChild("HumanoidRootPart")
		if not m62 then
			continue
		end
		local t30, n21
		if p.ImpactPosition then
			local m41 = q25.Position + q25.AssemblyLinearVelocity * math.clamp(v52, 0, 0.2) - p.ImpactPosition
			t30 = math.abs(m41.Y) <= q57.Height and Vector3.new(m41.X, 0, m41.Z).Magnitude <= q57.Range
			n21 = "Landing range"
		else
			t30, n21 = m47.InRange(m62.CFrame, q25.Position, m62.AssemblyLinearVelocity, q25.AssemblyLinearVelocity, v52, q57.Range, q57.Height, q57.Cone)
		end
		if not t30 then
			n65(p, "Filtered: " .. n21, v52)
			continue
		end
		n36(p)
		r30 = "Incoming · " .. p.Data.Name .. " · " .. math.round(v52 * 1000) .. " ms"
		if not q51 and not t25 then
			n65(p, n51, v52)
		elseif v52 > q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05) then
			n65(p, "Waiting for boss contact", v52)
		elseif v52 < r18 then
			t18 = p
			p18 = p.Hits[p30]
			r18 = v52
			p.NextContact = p.Hits[p30 + 1]
		end
	end
	for n17, p in r13.PuppetCues do
		if not p.Active or t41 > p.Expires or not n17:IsDescendantOf(workspace) then
			p.Active = false
			r13.PuppetCues[n17] = nil
			continue
		end
		local p30, v52 = m47.NextHit(p.Hits, p.Consumed, t41, 1, 0.025)
		if not p30 or not v52 or not q25 then
			continue
		end
		local n68 = typeof(p.Victim) == "Instance" and p.Victim:FindFirstChild("HumanoidRootPart")
		local k47 = p.Aim or (n68 and n68.Position) or p.ImpactPosition
		local m41 = q25.Position + q25.AssemblyLinearVelocity * math.clamp(v52, 0, 0.2) - k47
		if math.abs(m41.Y) > q57.Height or Vector3.new(m41.X, 0, m41.Z).Magnitude > q57.Range then
			n65(p, "Filtered: explosion range", v52)
			continue
		end
		n36(p)
		r30 = "Incoming · " .. p.Data.Name .. " · " .. math.round(v52 * 1000) .. " ms"
		if not q51 and not t25 then
			n65(p, n51, v52)
		elseif v52 > q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05) then
			n65(p, "Waiting for puppet explosion", v52)
		elseif v52 < r18 then
			t18 = p
			p18 = p.Hits[p30]
			r18 = v52
		end
	end
	local r6 = {}
	if n9 and q25 and (#r13.Projectiles > 0 or #r13.SkillCues > 0) then
		for v71, r45 in n9:GetChildren() do
			if r45:IsA("BasePart") then
				table.insert(r6, r45)
			end
		end
	end
	for p30 = #r13.SkillCues, 1, -1 do
		local p = r13.SkillCues[p30]
		if p.DashTrack and p.DashTrack.Canceled then
			p.Active = false
		end
		if not p.Active or t41 > p.Expires or not p.Target:IsDescendantOf(workspace) then
			p.Active = false
			table.remove(r13.SkillCues, p30)
			continue
		end
		local t28, v52 = m47.NextHit(p.Hits, p.Consumed, t41, 1, 0.025)
		if not t28 or not v52 or not q25 or p.Owner == "Animation" then
			continue
		end
		local r4 = false
		for v71, k65 in r13.Tracks do
			if k65.Target == p.Target and t4.Matches(k65.Data, p.Skill) and not k65.Canceled and #k65.Data.Times > 0 and p.Owner ~= "Cue" then
				r4 = true
				break
			end
		end
		if r4 and not p.Victim and not p.BeamFrom then
			if p.Predictive then
				p.Owner = "Animation"
			end
			continue
		end
		local t30 = false
		local n21 = "Skill geometry"
		if p.Victim then
			t30 = p.Victim == n9
			n21 = "Different target"
		elseif p.BeamFrom then
			for v71, r45 in r6 do
				local r23 = m47.SegmentBox(r45.CFrame, r45.Size + (if p.SweepSize then p.SweepSize else Vector3.one * p.BeamWidth), p.BeamFrom, p.BeamTo)
				if r23 and (not p49 or not workspace:Raycast(p.BeamFrom, (p.BeamTo - p.BeamFrom) * r23, p49)) then
					t30 = true
					break
				end
			end
			n21 = "Beam misses or is occluded"
		else
			local m62 = p.Target:FindFirstChild("HumanoidRootPart")
			if m62 then
				t30, n21 = m47.InRange(m62.CFrame, q25.Position, m62.AssemblyLinearVelocity, q25.AssemblyLinearVelocity, v52, q57.Range, q57.Height, if p.Radial then 360 else q57.Cone)
			end
		end
		if not t30 then
			n65(p, "Filtered: " .. n21, v52)
			continue
		end
		n36(p)
		r30 = "Incoming · " .. p.Skill .. " · " .. math.round(v52 * 1000) .. " ms"
		if not q51 and not t25 then
			n65(p, n51, v52)
		elseif v52 > q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05) then
			n65(p, "Waiting for skill contact", v52)
		elseif v52 < r18 then
			t18 = p
			p18 = p.Hits[t28]
			r18 = v52
			p.NextContact = p.Hits[t28 + 1]
		end
	end
	for p30 = #r13.Projectiles, 1, -1 do
		local p = r13.Projectiles[p30]
		if not p.Active or t41 >= p.Expires then
			p.Active = false
			table.remove(r13.Projectiles, p30)
			continue
		end
		v49.Advance(p, math.max(t41 - p.Started, 0), t41)
		if not p.Active then
			continue
		end
		if p.Sent or not q25 or #r6 == 0 then
			continue
		end
		local v52, q53 = v49.Predict(p, t41, r6, q25.AssemblyLinearVelocity, math.max(0.35, q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05)), p49 and function(v23, m64)
			return workspace:Raycast(v23, m64 - v23, p49) ~= nil
		end)
		if not v52 then
			n65(p, q53)
			continue
		end
		n36(p)
		r30 = "Incoming · " .. p.Data.Name .. " · " .. math.round(v52 * 1000) .. " ms"
		if not q51 and not t25 then
			n65(p, n51, v52)
		elseif v52 > q57.LeadMs / 1000 + r13.Ping / 2 + math.min(k15, 0.05) then
			n65(p, "Waiting for projectile contact", v52)
		elseif v52 < r18 then
			t18 = p
			p18 = p.ProjectileId
			r18 = v52
		end
	end
	if t18 then
		if t25 and (t18 ~= t25.Track or p18 ~= t25.Contact) then
			local v45 = if t25.Animation then t25.Animation.TimePosition >= t25.Contact else t41 >= t25.ContactAt
			if v45 then
				p52()
			end
		end
		p67.Detail.Text = t18.Target.Name .. " · " .. t18.Data.Name .. " · " .. math.round(r18 * 1000) .. " ms"
		r53(t18, p18, r18, t41)
	end
	if t41 >= k16 then
		k16 = t41 + 0.15
		p67.SetFoundry(k70.Foundry(workspace, workspace:GetServerTimeNow()))
		if not t18 then
			p67.Detail.Text = r30 or (if q51 then "Watching for attacks" else n51)
		end
		p67.Counters.Text = string.format("Observed %d   Incoming %d\nSent %d   Confirmed %d", r13.Detected, r13.Incoming, r13.Sent, r13.Confirmed)
		if workspace.CurrentCamera then
			local k68 = workspace.CurrentCamera.ViewportSize
			p67.Frame.AutoScale.Scale = math.clamp(math.min((k68.X - 30) / 420, (k68.Y - 40) / p67.Frame:GetAttribute("ExpandedHeight")), 0.45, 1)
		end
	end
end)

t36("Loaded · place " .. game.PlaceId .. " · version " .. game.PlaceVersion)
t36("Settings " .. (if p61.Available then "saved per player" else "are session only: executor file access unavailable") .. " · [ toggles · ] opens/closes")
t36("Auto Parry · animation, action and contact listeners ready")
if n55 then
	r13.SetAutoHeartpiercer(true)
end
