local player = game.Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local root = char:WaitForChild("HumanoidRootPart")

-- GUI
local gui = Instance.new("ScreenGui", game.CoreGui)
local frame = Instance.new("Frame", gui)

frame.Size = UDim2.new(0,240,0,260)
frame.Position = UDim2.new(0.4,0,0.3,0)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.Active = true
frame.Draggable = true

local function button(name,y,func)
	local b = Instance.new("TextButton",frame)
	b.Size = UDim2.new(1,-10,0,35)
	b.Position = UDim2.new(0,5,0,y)
	b.Text = name
	b.BackgroundColor3 = Color3.fromRGB(35,35,35)
	b.TextColor3 = Color3.new(1,1,1)
	b.MouseButton1Click:Connect(func)
end

-- SAFE FIND SECRET
button("Safe Find Secret",10,function()

	local closest = nil
	local distance = 500

	for _,v in pairs(workspace:GetDescendants()) do
		if v:IsA("BasePart") then
			
			local name = string.lower(v.Name)
			
			if name:find("secret") or name:find("key") or name:find("button") then
				
				local d = (root.Position - v.Position).Magnitude
				
				if d < distance then
					distance = d
					closest = v
				end
				
			end
		end
	end

	if closest then
		root.CFrame = closest.CFrame + Vector3.new(0,4,0)
	end

end)

-- SECRET ESP
button("Secret ESP",50,function()

	for _,v in pairs(workspace:GetDescendants()) do
		if v:IsA("BasePart") then
			
			local name = string.lower(v.Name)
			
			if name:find("secret") or name:find("key") or name:find("button") then
				
				local h = Instance.new("Highlight")
				h.Parent = v
				h.FillColor = Color3.fromRGB(255,0,0)
				
			end
			
		end
	end

end)

-- SPEED
button("Speed Boost",90,function()
	char.Humanoid.WalkSpeed = 70
end)

-- NOCLIP
button("Noclip",130,function()
	for _,v in pairs(char:GetDescendants()) do
		if v:IsA("BasePart") then
			v.CanCollide = false
		end
	end
end)

-- TELEPORT FORWARD
button("Teleport Forward",170,function()
	root.CFrame = root.CFrame + root.CFrame.LookVector * 20
end)

-- AUTO ESCAPE
button("Auto Escape",210,function()

	for _,v in pairs(workspace:GetDescendants()) do
		if v:IsA("BasePart") and string.lower(v.Name):find("exit") then
			root.CFrame = v.CFrame + Vector3.new(0,4,0)
			break
		end
	end

end)
