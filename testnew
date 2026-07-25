local v1 = loadstring(game:HttpGet("https://github.com/Footagesus/WindUI/releases/latest/download/main.lua"))()
local LocalPlayer, u9, HumanoidRootPart, u23, u26, u27, u28, u32, u33, t1, u37, t2, v39, v56, v58, v61, v63, n8, v69, u75, u76, v79

do
	local n3, n4, u29, u36, u85, u87
	local Players = game:GetService("Players")

	LocalPlayer = Players.LocalPlayer

	local u91, u92, u93, u94, u95, u96, v171, t17

	do
		local u86, u88, u132, u133, u134, u135
		local u97, u98, u99, u100, u101, u102, u103, v131, t12, t13, v143, v145

		do
			local s1, u17, n2, u21, u22
			local RunService

			do
				local u30, u31, n5
				local u42, u43, v70, v71

				do
					local Humanoid
					local TweenService, UserInputService

					do
						local u18, n1
						local CoinCollected, RoundStart, RoundEndFade, cFrame

						do
							local ReplicatedStorage = game:GetService("ReplicatedStorage")

							TweenService = game:GetService("TweenService")
							game:GetService("VirtualUser")
							RunService = game:GetService("RunService")
							UserInputService = game:GetService("UserInputService")
							game:GetService("TextChatService")

							local CurrentCamera = workspace.CurrentCamera

							u9 = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
							HumanoidRootPart = u9:WaitForChild("HumanoidRootPart")
							Humanoid = u9:WaitForChild("Humanoid")
							CoinCollected = ReplicatedStorage.Remotes.Gameplay:WaitForChild("CoinCollected")
							RoundStart = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("Gameplay"):WaitForChild("RoundStart")
							RoundEndFade = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("Gameplay"):WaitForChild("RoundEndFade")
							s1 = "Egg"
							cFrame = CFrame.new(0, 10, 0)
							u17 = false
							u18 = false
							n1 = 0
							n2 = 15
							u21 = false
							u22 = false
							u23 = true
							n3 = 2.8
							n4 = 1
							u26 = false
							u27 = false
							u28 = false
							u29 = false
							u30 = false
							u31 = false
							u32 = false
							u33 = true
							n5 = 70
							CurrentCamera.FieldOfView = 70
						end

						t1 = {}
						u36 = false
						u37 = false
						t2 = {
							shoot = {
								borderFrame = nil,
								button = nil,
								borderGradient = nil,
								btnGradient = nil,
								stroke = nil,
							},
							knife = {
								borderFrame = nil,
								button = nil,
								borderGradient = nil,
								btnGradient = nil,
								stroke = nil,
							},
							getGun = {
								borderFrame = nil,
								button = nil,
								borderGradient = nil,
								btnGradient = nil,
								stroke = nil,
							},
						}

						function v39(p1)
							if p1.borderFrame and p1.button then
								if not u37 then
									p1.borderFrame.BackgroundColor3 = Color3.fromHex("#7a1fa2")
									p1.borderFrame.BackgroundTransparency = 0
									p1.button.BackgroundColor3 = Color3.fromHex("#2d0047")
									p1.button.BackgroundTransparency = 0

									if p1.borderGradient then
										p1.borderGradient.Transparency = NumberSequence.new(0)
									end

									if p1.btnGradient then
										p1.btnGradient.Transparency = NumberSequence.new(0)
									end

									if p1.stroke then
										p1.stroke.Transparency = 0
									end
								else
									p1.borderFrame.BackgroundColor3 = Color3.fromHex("#7a1fa2")
									p1.borderFrame.BackgroundTransparency = 0.7
									p1.button.BackgroundColor3 = Color3.fromHex("#2d0047")
									p1.button.BackgroundTransparency = 0.6

									if p1.borderGradient then
										p1.borderGradient.Transparency = NumberSequence.new(0.3)
									end

									if p1.btnGradient then
										p1.btnGradient.Transparency = NumberSequence.new(0.4)
									end

									if p1.stroke then
										p1.stroke.Transparency = 0.7

										return
									end
								end

								return
							end
						end

						do
							local _ = t2
							local _ = v39
						end

						u42 = v1
						u43 = TweenService

						local v46

						do
							local function v44()
								local v263 = nil
								local n6 = 1e999

								for _, child in pairs(workspace:GetChildren()) do
									if child:FindFirstChild("CoinContainer") then
										for _, child2 in pairs(child.CoinContainer:GetChildren()) do
											if child2:GetAttribute("CoinID") == s1 and child2:FindFirstChild("TouchInterest") then
												local Magnitude = (HumanoidRootPart.Position - child2.Position).Magnitude

												if Magnitude < n6 then
													v263 = child2
													n6 = Magnitude
												end
											end
										end
									end
								end

								return v263, n6
							end

							do
								local u45 = TweenService

								function v46(p2, p3)
									local v272 = u45:Create(HumanoidRootPart, TweenInfo.new(p3, Enum.EasingStyle.Linear), {
										CFrame = p2,
									})

									v272:Play()

									return v272
								end
							end

							do
								local _ = v44
								local _ = v46
							end
							local u50 = v44
							local u51 = v46

							spawn(function()
								while true do
									if u17 and not u18 and u9 and HumanoidRootPart then
										local v273, v274 = u50()

										if v273 then
											local CFrame2 = v273.CFrame
											local v276 = u51(CFrame2, v274 / n2)

											repeat
												task.wait()
											until not v273:FindFirstChild("TouchInterest") or not u17

											v276:Cancel()
										end
									end

									task.wait(0.1)
								end
							end)
						end

						LocalPlayer.CharacterAdded:Connect(function(character)
							u9 = character
							HumanoidRootPart = character:WaitForChild("HumanoidRootPart")
							Humanoid = character:WaitForChild("Humanoid")
							u17 = false

							if u30 then
								updateNoClip(true)
							end

							if u31 then
								updateInvisible(true)
							end

							if u32 then
								startAntiFling(true)
							end
						end)

						local OnClientEvent = CoinCollected.OnClientEvent
						local u53 = v46
						local u54 = cFrame

						OnClientEvent:Connect(function(p4, p5, p6)
							if p4 == s1 then
								n1 = n1 + 1

								if p5 == p6 then
									u18 = true
									u17 = false

									if u22 then
										u53(u54, 2).Completed:Wait()
									end

									if u9:FindFirstChild("Humanoid") then
										u9.Humanoid.Health = 0
									end

									task.wait(6)
									u18 = false
								end
							end
						end)
						RoundStart.OnClientEvent:Connect(function()
							u22 = true

							if u21 then
								u17 = true
							end
						end)
						RoundEndFade.OnClientEvent:Connect(function()
							u22 = false
							u17 = false
						end)

						local u55 = Players

						function v56()
							for _, player in ipairs(u55:GetPlayers()) do
								if player.Backpack:FindFirstChild("Knife") or player.Character and player.Character:FindFirstChild("Knife") then
									return player
								end
							end

							return nil
						end
					end

					local u64, u65

					do
						local u57 = Players

						function v58()
							for _, player in ipairs(u57:GetPlayers()) do
								if player.Backpack:FindFirstChild("Gun") or player.Character and player.Character:FindFirstChild("Gun") then
									return player
								end
							end

							return nil
						end

						local u59 = LocalPlayer
						local u60 = Players

						function v61()
							local n7 = 1e999
							local v286 = nil
							local v287 = u59.Character and u59.Character:FindFirstChild("HumanoidRootPart")

							if v287 then
								for _, player in ipairs(u60:GetPlayers()) do
									if player ~= u59 and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
										local Magnitude = (v287.Position - player.Character.HumanoidRootPart.Position).Magnitude

										if Magnitude < n7 then
											n7 = Magnitude
											v286 = player
										end
									end
								end

								return v286
							end

							return nil
						end

						local u62 = LocalPlayer

						function v63(p7)
							local Character = p7.Character

							if Character and Character:FindFirstChild("HumanoidRootPart") then
								if not u29 or not Character:FindFirstChild("Head") then
									local HumanoidRootPart2 = Character.HumanoidRootPart
									local Humanoid2 = Character:FindFirstChild("Humanoid")
									local AssemblyLinearVelocity = HumanoidRootPart2.AssemblyLinearVelocity
									local v296 = Humanoid2 and Humanoid2.MoveDirection or Vector3.new()

									return (HumanoidRootPart2.Position + AssemblyLinearVelocity * Vector3.new(0.75, 0.5, 0.75) * (n3 / 15) + v296 * n3)
										* (u62:GetNetworkPing() * 1000 * ((n4 - 1) * 0.01) + 1)
								end

								return Character.Head.Position
							end

							return Vector3.new()
						end

						u64 = LocalPlayer
						u65 = v63
						n8 = 16

						local u67 = LocalPlayer
						local u68 = v1

						function v69()
							local v307 = nil

							for _, child in ipairs(workspace:GetChildren()) do
								if child:FindFirstChild("CoinContainer") then
									v307 = child

									break
								end
							end

							if v307 then
								local GunDrop = v307:FindFirstChild("GunDrop")

								if GunDrop then
									local HumanoidRootPartCFrame = HumanoidRootPart.CFrame

									HumanoidRootPart.CFrame = GunDrop.CFrame + Vector3.new(0, 5, 0)

									if u67.Backpack.ChildAdded:Wait(2) then
										task.wait(0.3)
										HumanoidRootPart.CFrame = HumanoidRootPartCFrame
										u68:Notify({
											Title = "Auto Get Gun",
											Content = "Successfully picked up the dropped gun!",
											Duration = 3,
											Icon = "check",
										})
									end

									return
								end

								return
							end
						end
						function v70(p8)
							if u9 then
								for _, descendant in ipairs(u9:GetDescendants()) do
									if descendant:IsA("BasePart") then
										descendant.CanCollide = not p8
									end
								end

								return
							end
						end
						function v71(p9)
							if u9 then
								for _, descendant in ipairs(u9:GetDescendants()) do
									if descendant:IsA("BasePart") then
										descendant.Transparency = p9 and 1 or 0
									end
								end

								for _, child in ipairs(u9:GetChildren()) do
									if child:IsA("Accessory") then
										for _, descendant in ipairs(child:GetDescendants()) do
											if descendant:IsA("BasePart") then
												descendant.Transparency = p9 and 1 or 0
											end
										end
									end
								end

								if Humanoid then
									for _, child in ipairs(Humanoid:GetChildren()) do
										if child:IsA("Sound") then
											child.Volume = p9 and 0 or 1
										end
									end
								end

								return
							end
						end

						local CharacterAdded = LocalPlayer.CharacterAdded
						local u73 = v70
						local u74 = v71

						CharacterAdded:Connect(function(p10)
							u9 = p10
							HumanoidRootPart = p10:WaitForChild("HumanoidRootPart")
							Humanoid = p10:WaitForChild("Humanoid")

							if u30 then
								u73(true)
							end

							if u31 then
								u74(true)
							end

							if u32 then
								startAntiFling(true)
							end

							p10.DescendantAdded:Connect(function(descendant)
								if u30 and descendant:IsA("BasePart") then
									descendant.CanCollide = false
								end

								if u31 and descendant:IsA("BasePart") then
									descendant.Transparency = 1
								end
							end)
						end)
					end

					u75 = nil
					u76 = RunService

					local RenderStepped = RunService.RenderStepped
					local u78 = v56

					RenderStepped:Connect(function()
						if u29 then
							local v326 = u78()

							if v326 and v326.Character and v326.Character:FindFirstChild("Head") then
								local CurrentCamera = workspace.CurrentCamera
								local HeadPosition = v326.Character.Head.Position

								CurrentCamera.CFrame = CFrame.lookAt(CurrentCamera.CFrame.Position, HeadPosition)
							end
						end
					end)
					v1:AddTheme({
						Name = "Purple Neon",
						Accent = Color3.fromHex("#c026d3"),
						Dialog = Color3.fromHex("#1a0033"),
						Outline = Color3.fromHex("#e879f9"),
						Text = Color3.fromHex("#f3e8ff"),
						Placeholder = Color3.fromHex("#d8b4fe"),
						Background = Color3.fromHex("#0c001f"),
						Button = Color3.fromHex("#3b0764"),
						Icon = Color3.fromHex("#e879f9"),
					})
					v1:AddTheme({
						Name = "Cyber Purple",
						Accent = Color3.fromHex("#a855f7"),
						Dialog = Color3.fromHex("#1f0a33"),
						Outline = Color3.fromHex("#c084fc"),
						Text = Color3.fromHex("#f3e8ff"),
						Placeholder = Color3.fromHex("#c4b5fd"),
						Background = Color3.fromHex("#0f051a"),
						Button = Color3.fromHex("#4c1d95"),
						Icon = Color3.fromHex("#d946ef"),
					})
					v1:AddTheme({
						Name = "Magenta Neon",
						Accent = Color3.fromHex("#ff00ff"),
						Dialog = Color3.fromHex("#140022"),
						Outline = Color3.fromHex("#ff77ff"),
						Text = Color3.fromHex("#ffffff"),
						Placeholder = Color3.fromHex("#ff99ff"),
						Background = Color3.fromHex("#0a0014"),
						Button = Color3.fromHex("#4a007a"),
						Icon = Color3.fromHex("#ff00ff"),
					})
					v1:AddTheme({
						Name = "Halloween",
						Accent = Color3.fromHex("#271700"),
						Dialog = Color3.fromHex("#3f2400"),
						Outline = Color3.fromHex("#FFFFFF"),
						Text = Color3.fromHex("#FFFFFF"),
						Placeholder = Color3.fromHex("#7a7a7a"),
						Background = Color3.fromHex("#3f2400"),
						Button = Color3.fromHex("#52525b"),
						Icon = Color3.fromHex("#ff9100"),
					})
					v1:AddTheme({
						Name = "Crimson",
						Accent = Color3.fromHex("#271700"),
						Dialog = Color3.fromHex("#2b0000"),
						Outline = Color3.fromHex("#FFFFFF"),
						Text = Color3.fromHex("#FFFFFF"),
						Placeholder = Color3.fromHex("#7a7a7a"),
						Background = Color3.fromHex("#2b0000"),
						Button = Color3.fromHex("#52525b"),
						Icon = Color3.fromHex("#b82500"),
					})
					v1:AddTheme({
						Name = "Ocean",
						Accent = Color3.fromHex("#271700"),
						Dialog = Color3.fromHex("#002c41"),
						Outline = Color3.fromHex("#FFFFFF"),
						Text = Color3.fromHex("#FFFFFF"),
						Placeholder = Color3.fromHex("#7a7a7a"),
						Background = Color3.fromHex("#002c41"),
						Button = Color3.fromHex("#52525b"),
						Icon = Color3.fromHex("#0077ff"),
					})
					v1:AddTheme({
						Name = "Dark",
						Accent = Color3.fromHex("#18181b"),
						Dialog = Color3.fromHex("#161616"),
						Outline = Color3.fromHex("#FFFFFF"),
						Text = Color3.fromHex("#FFFFFF"),
						Placeholder = Color3.fromHex("#7a7a7a"),
						Background = Color3.fromHex("#101010"),
						Button = Color3.fromHex("#52525b"),
						Icon = Color3.fromHex("#a1a1aa"),
					})
					v79 = v1:CreateWindow({
						Title = "Zuri Hub",
						Icon = "zap",
						Author = "YT: ZuriScripts",
						Folder = "ToolScriptsHub",
						Size = UDim2.fromOffset(580, 460),
						MinSize = Vector2.new(560, 350),
						MaxSize = Vector2.new(850, 560),
						Transparent = true,
						Theme = "Purple Neon",
						Resizable = false,
						SideBarWidth = 200,
						BackgroundImageTransparency = 0.42,
						HideSearchBar = false,
						ScrollBarEnabled = true,
						User = {
							Enabled = true,
							Anonymous = false,
							Callback = 23,
						},
					})
					v79:EditOpenButton({
						Title = "Zuri Hub",
						Icon = "crown",
						CornerRadius = UDim.new(0, 16),
						StrokeThickness = 2,
						Color = ColorSequence.new(Color3.fromHex("#c026d3"), Color3.fromHex("#7b2cbf")),
						OnlyMobile = false,
						Enabled = true,
						Draggable = true,
					})
					v79:Tag({
						Title = "Beta",
						Color = Color3.fromHex("#a855f7"),
						Radius = 8,
					})
					v1:SetTheme("Purple Neon")
					v79:ToggleTransparency(true)

					local u80 = v1

					v79:CreateTopbarButton("DarkMode", "moon", function()
						u80:SetTheme("Dark")
					end, 990)

					local u81 = v1

					v79:CreateTopbarButton("Event", "candy", function()
						u81:SetTheme("Halloween")
					end, 990)

					local spawn2 = task.spawn
					local u83 = LocalPlayer
					local u84 = TweenService

					spawn2(function()
						local ToolScriptsHub = u83.PlayerGui:FindFirstChild("ToolScriptsHub")

						if ToolScriptsHub then
							local u330 = nil

							for _, descendant in ipairs(ToolScriptsHub:GetDescendants()) do
								if descendant:IsA("TextLabel") and descendant.Text == "KaiScripts Hub" then
									u330 = descendant

									break
								end
							end

							if u330 then
								local UIGradient = Instance.new("UIGradient")

								UIGradient.Name = "TitleShine"
								UIGradient.Color = ColorSequence.new({
									ColorSequenceKeypoint.new(0, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(0.3, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(0.5, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(0.7, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(1, Color3.new(1, 1, 1)),
								})
								UIGradient.Transparency = NumberSequence.new({
									NumberSequenceKeypoint.new(0, 0.9),
									NumberSequenceKeypoint.new(0.3, 0.6),
									NumberSequenceKeypoint.new(0.5, 0),
									NumberSequenceKeypoint.new(0.7, 0.6),
									NumberSequenceKeypoint.new(1, 0.9),
								})
								UIGradient.Rotation = 0
								UIGradient.Parent = u330

								local spawn3 = task.spawn
								local u335 = UIGradient

								spawn3(function()
									while u335.Parent == u330 do
										u84:Create(u335, TweenInfo.new(1.5, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut), {
											Offset = Vector2.new(-1, 0),
										}):Play()
										task.wait(1.5)
										u335.Offset = Vector2.new(1, 0)
										task.wait()
									end
								end)
							end

							local u336 = nil

							for _, descendant in ipairs(ToolScriptsHub:GetDescendants()) do
								if descendant:IsA("Frame") then
									for _, child in ipairs(descendant:GetChildren()) do
										if child:IsA("TextLabel") and child.Text == "Beta" then
											u336 = descendant

											break
										end
									end
								end

								if u336 then
									break
								end
							end

							if u336 then
								local UIGradient = Instance.new("UIGradient")

								UIGradient.Name = "BetaShine"
								UIGradient.Color = ColorSequence.new({
									ColorSequenceKeypoint.new(0, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(0.3, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(0.5, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(0.7, Color3.new(1, 1, 1)),
									ColorSequenceKeypoint.new(1, Color3.new(1, 1, 1)),
								})
								UIGradient.Transparency = NumberSequence.new({
									NumberSequenceKeypoint.new(0, 0.8),
									NumberSequenceKeypoint.new(0.3, 0.4),
									NumberSequenceKeypoint.new(0.5, 0),
									NumberSequenceKeypoint.new(0.7, 0.4),
									NumberSequenceKeypoint.new(1, 0.8),
								})
								UIGradient.Rotation = 0
								UIGradient.Parent = u336

								local spawn4 = task.spawn
								local u343 = UIGradient

								spawn4(function()
									while u343.Parent == u336 do
										u84:Create(u343, TweenInfo.new(1.2, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut), {
											Offset = Vector2.new(-1, 0),
										}):Play()
										task.wait(1.2)
										u343.Offset = Vector2.new(1, 0)
										task.wait()
									end
								end)
							end

							return
						end
					end)
					u85 = nil
					u86 = nil
					u87 = false
					u88 = false

					local u89 = UserInputService

					local function v90(p11, p12, p13)
						local u347 = false
						local p14Position = nil
						local Position = nil
						local u350 = p13
						local u351 = p11

						local function v352(p14)
							if not u350() then
								if p14.UserInputType == Enum.UserInputType.MouseButton1 or p14.UserInputType == Enum.UserInputType.Touch then
									u347 = true
									p14Position = p14.Position
									Position = u351.Position
								end

								return
							end
						end

						p12.InputBegan:Connect(v352)
						p11.InputBegan:Connect(v352)

						local InputChanged = u89.InputChanged
						local u354 = p13
						local u355 = p11

						InputChanged:Connect(function(p15)
							if
								u347
								and not u354()
								and (p15.UserInputType == Enum.UserInputType.MouseMovement or p15.UserInputType == Enum.UserInputType.Touch)
							then
								local v479 = p15.Position - p14Position

								u355.Position = UDim2.new(Position.X.Scale, Position.X.Offset + v479.X, Position.Y.Scale, Position.Y.Offset + v479.Y)
							end
						end)
						u89.InputEnded:Connect(function(input)
							if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
								u347 = false
							end
						end)
					end

					u91 = LocalPlayer
					u92 = TweenService
					u93 = v56
					u94 = v1
					u95 = v63
					u96 = v90
					u97 = LocalPlayer
					u98 = TweenService
					u99 = v56
					u100 = v1
					u101 = v61

					function u102(p16)
						local Knife = u64.Character:FindFirstChild("Knife")

						if not Knife and u64.Backpack:FindFirstChild("Knife") then
							u64.Character.Humanoid:EquipTool(u64.Backpack.Knife)
							task.wait(0.2)
							Knife = u64.Character:FindFirstChild("Knife")
						end

						if Knife then
							local v299 = u65(p16)
							local KnifeThrown = Knife.Events.KnifeThrown
							local cFrame = CFrame.new(u64.Character.RightHand.Position)
							local v302 = (function(...)
								local t3 = { ... }

								t3.n = select("#", ...)

								return t3
							end)(CFrame.new(v299))

							KnifeThrown:FireServer(cFrame, unpack(v302, 1, v302.n))

							return true
						end

						return false
					end

					u103 = v90
				end

				local v104 = v79:Section({
					Title = "Main",
					Icon = "monitor",
					Opened = false,
				}):Tab({
					Title = "Player",
					Icon = "gamepad-2",
					Locked = false,
				})

				v104:Paragraph({
					Title = "Zuri Hub",
					Desc = "The only MM2 Hub you will need!",
				})
				v104:Divider()

				local t4 = {
					Title = "Player Speed!",
					Step = 1,
					Value = {
						Min = 20,
						Max = 500,
						Default = 20,
					},
				}
				local u106 = LocalPlayer

				function t4.Callback(p17)
					if u106.Character and u106.Character.Humanoid then
						u106.Character.Humanoid.WalkSpeed = p17
					end
				end

				v104:Slider(t4)

				local t5 = {
					Title = "Player Jump Power!",
					Step = 1,
					Value = {
						Min = 50,
						Max = 1000,
						Default = 70,
					},
				}
				local u108 = LocalPlayer

				function t5.Callback(p18)
					if u108.Character and u108.Character.Humanoid then
						u108.Character.Humanoid.JumpPower = p18
					end
				end

				v104:Slider(t5)
				v104:Divider()
				v104:Slider({
					Title = "Field of View (FOV)",
					Step = 1,
					Value = {
						Min = 70,
						Max = 120,
						Default = 70,
					},
					Callback = function(p19)
						n5 = p19
						workspace.CurrentCamera.FieldOfView = p19
					end,
				})
				v104:Divider()

				local t6 = {}

				for _, player in ipairs(Players:GetPlayers()) do
					if player ~= LocalPlayer then
						local playerName = player.Name

						table.insert(t6, playerName)
					end
				end
				local u113 = t6[1] or ""
				v104:Dropdown({
					Title = "Select Player",
					Values = t6,
					Value = u113,
					Callback = function(p20)
						u113 = p20
					end,
				})

				local t7 = {
					Title = "Teleport to Player",
					Desc = "Move your character next to the selected player",
				}
				local u115 = Players

				local function u116(p21)
					if p21 and p21.Character then
						local HumanoidRootPart3 = p21.Character:FindFirstChild("HumanoidRootPart")

						if HumanoidRootPart3 then
							u43:Create(HumanoidRootPart, TweenInfo.new(0.5, Enum.EasingStyle.Linear), {
								CFrame = HumanoidRootPart3.CFrame * CFrame.new(0, 0, 2),
							}):Play()
							u42:Notify({
								Title = "Teleported",
								Content = "You moved to " .. p21.Name,
								Duration = 2,
							})

							return
						end

						return
					end

					u42:Notify({
						Title = "Error",
						Content = "Player not found or not in game!",
						Duration = 2,
					})
				end

				function t7.Callback()
					local v378 = u115:FindFirstChild(u113)

					if v378 then
						u116(v378)
					end
				end

				v104:Button(t7)
				v104:Divider()

				local t8 = {
					Title = "NoClip",
				}
				local u118 = t1
				local u119 = v70
				local u120 = v1

				function t8.Callback(p22)
					u30 = p22
					u118.NoClip = p22
					u119(p22)
					u120:Notify({
						Title = "NoClip",
						Content = p22 and "Enabled" or "Disabled",
						Duration = 2,
					})
				end

				v104:Toggle(t8)

				local t9 = {
					Title = "Ghost",
					Desc = "(UNDER DEVELOPMENT)",
				}
				local u122 = t1
				local u123 = v71

				function t9.Callback(p23)
					u31 = p23
					u122.ClientInvisible = p23
					u123(p23)
				end

				v104:Toggle(t9)
			end

			local v124 = v79:Section({
				Title = "Farms",
				Icon = "bitcoin",
				Opened = false,
			}):Tab({
				Title = "Autofarm Settings",
				Icon = "settings",
				Locked = false,
			})

			v124:Paragraph({
				Title = "Instructions!",
				Desc = "We suggest doing only 22 below",
			})
			v124:Divider()
			v124:Dropdown({
				Title = "Farm Type",
				Values = {
					"Egg",
					"Coin",
					"Candy",
					"SnowToken",
				},
				Value = "SnowToken",
				Callback = function(p24)
					s1 = p24
				end,
			})
			v124:Slider({
				Title = "Auto Farm Speed",
				Step = 1,
				Value = {
					Min = 5,
					Max = 25,
					Default = 20,
				},
				Callback = function(p25)
					n2 = p25
				end,
			})

			local t10 = {
				Title = "Enable Autofarm",
				Default = false,
			}
			local u126 = t1
			local u127 = v1

			function t10.Callback(p26)
				u21 = p26
				u126.AutoFarm = p26

				if not u23 then
					if not p26 then
						u17 = false
						u127:Notify({
							Title = "Autofarm Disabled",
							Content = "Autofarm stopped.",
							Duration = 3,
							Icon = "x",
						})

						return
					end

					if u22 then
						u17 = true
					end

					u127:Notify({
						Title = "Autofarm Enabled",
						Content = "Farming will start when the round begins: " .. s1,
						Duration = 3,
						Icon = "check",
					})

					return
				end
			end

			v124:Toggle(t10)

			local v128 = v79:Section({
				Title = "Optimization",
				Icon = "hard-drive",
				Opened = false,
			}):Tab({
				Title = "   Optimization Mode",
				Icon = "turtle",
				Locked = false,
			})

			v128:Paragraph({
				Title = "Information!",
				Desc = "This mode disable shadows and lows roblox graphics.",
			})
			v128:Divider()
			v128:Button({
				Title = "Enable Low Optimization Mode",
				Callback = 42,
			})

			local t11 = {
				Title = "Enable Ultra Low Optimization Mode",
			}
			local u130 = v1

			function t11.Callback()
				for _, descendant in ipairs(workspace:GetDescendants()) do
					if descendant:IsA("BasePart") then
						descendant.CastShadow = false
						descendant.Material = Enum.Material.SmoothPlastic
					end

					if descendant:IsA("Decal") or descendant:IsA("Texture") then
						descendant.Transparency = 1
					end

					if descendant:IsA("ParticleEmitter") or descendant:IsA("Trail") then
						descendant.Enabled = false
					end
				end

				local Lighting = game:GetService("Lighting")

				for _, child in ipairs(Lighting:GetChildren()) do
					if child:IsA("BloomEffect") or child:IsA("SunRaysEffect") or child:IsA("ColorCorrectionEffect") or child:IsA("DepthOfFieldEffect") then
						child.Enabled = false
					end
				end

				Lighting.GlobalShadows = false
				Lighting.FogEnd = 9000000000
				Lighting.Brightness = 1
				Lighting.ClockTime = 14
				pcall(0)
				u130:Notify({
					Title = "Ultra Low Mode Enabled",
					Content = "Graphics heavily reduced for max performance.",
					Duration = 4,
					Icon = "zap",
				})
			end

			v128:Button(t11)
			v131 = v79:Section({
				Title = "ESP",
				Icon = "eye",
				Opened = false,
			}):Tab({
				Title = "Main",
				Icon = "pin",
				Locked = false,
			})
			u132 = false
			u133 = false
			u134 = false
			u135 = false
			t12 = {}
			t13 = {}

			local color3 = Color3.fromRGB(0, 255, 120)
			local color3_2 = Color3.fromRGB(0, 180, 255)
			local color3_3 = Color3.fromRGB(255, 60, 60)
			local u141 = color3_2
			local u142 = color3

			function v143(p27)
				if not p27.Backpack:FindFirstChild("Knife") and (not p27.Character or not p27.Character:FindFirstChild("Knife")) then
					if not p27.Backpack:FindFirstChild("Gun") and (not p27.Character or not p27.Character:FindFirstChild("Gun")) then
						return u142
					end

					return u141
				end

				return color3_3
			end

			local u144 = t12

			function v145()
				for _, v in pairs(u144) do
					local u393 = v

					pcall(function()
						u393:Remove()
					end)
				end

				table.clear(u144)
			end

			local _ = t13
			local _ = LocalPlayer
			local _ = t12
			local RenderStepped = RunService.RenderStepped
			local u150 = t12
			local u151 = v143

			RenderStepped:Connect(function()
				if u134 then
					local CurrentCamera = workspace.CurrentCamera
					local vector2 = Vector2.new(CurrentCamera.ViewportSize.X / 2, 0)

					for k, v in pairs(u150) do
						local Character = k.Character

						if not Character or not Character:FindFirstChild("Head") then
							v.Visible = false
						else
							local v405, v406 = CurrentCamera:WorldToViewportPoint(Character.Head.Position)

							if not v406 then
								v.Visible = false
							else
								v.From = vector2
								v.To = Vector2.new(v405.X, v405.Y)
								v.Color = u151(k)
								v.Visible = true
							end
						end
					end

					return
				end
			end)
		end

		local u152 = Players
		local u153 = LocalPlayer
		local u154 = v143
		local u155 = t13
		local spawn5 = task.spawn

		local function u157()
			for _, player in ipairs(u152:GetPlayers()) do
				if player ~= u153 and player.Character then
					local Character = player.Character
					local v410 = u154(player)
					local EspHighlight = Character:FindFirstChild("EspHighlight")

					if not u132 and not u133 then
						if EspHighlight then
							EspHighlight:Destroy()
						end
					else
						if not EspHighlight then
							EspHighlight = Instance.new("Highlight")
							EspHighlight.Name = "EspHighlight"
							EspHighlight.Parent = Character
						end

						EspHighlight.FillColor = v410
						EspHighlight.FillTransparency = u132 and 0.5 or 1
						EspHighlight.OutlineColor = v410
						EspHighlight.OutlineTransparency = u133 and 0.05 or 1
					end

					if u135 and Character:FindFirstChild("Head") and not u155[player] then
						local BillboardGui = Instance.new("BillboardGui")

						BillboardGui.Size = UDim2.new(0, 200, 0, 45)
						BillboardGui.StudsOffset = Vector3.new(0, 3, 0)
						BillboardGui.AlwaysOnTop = true
						BillboardGui.MaxDistance = 350
						BillboardGui.Parent = Character.Head

						local TextLabel = Instance.new("TextLabel")

						TextLabel.Size = UDim2.new(1, 0, 1, 0)
						TextLabel.BackgroundTransparency = 1
						TextLabel.Text = player.Name
						TextLabel.TextColor3 = v410
						TextLabel.TextScaled = true
						TextLabel.Font = Enum.Font.GothamBold
						TextLabel.TextStrokeTransparency = 0.3
						TextLabel.TextStrokeColor3 = Color3.new(0, 0, 0)
						TextLabel.Parent = BillboardGui
						u155[player] = BillboardGui
					end
				end
			end
		end

		spawn5(function()
			while true do
				u157()
				task.wait(0.12)
			end
		end)
		v131:Toggle({
			Title = "Enable ESP",
			Callback = function(p28)
				u132 = p28
			end,
		})
		v131:Toggle({
			Title = "Enable Hitbox",
			Callback = function(p29)
				u133 = p29
			end,
		})

		local t14 = {
			Title = "Enable Tracers",
		}
		local u159 = Players
		local u160 = LocalPlayer
		local u161 = t12
		local u162 = v145

		function t14.Callback(p30)
			u134 = p30

			if not p30 then
				u162()

				return
			end

			for _, player in ipairs(u159:GetPlayers()) do
				if player ~= u160 and not u161[player] then
					local drawing = Drawing.new("Line")

					drawing.Thickness = 1.65
					drawing.Transparency = 0.78
					u161[player] = drawing
				end
			end
		end

		v131:Toggle(t14)
		v131:Toggle({
			Title = "Show Names",
			Callback = function(p31)
				u135 = p31
			end,
		})

		for _, player in ipairs(Players:GetPlayers()) do
			if player ~= LocalPlayer and not t12[player] then
				local drawing = Drawing.new("Line")

				drawing.Thickness = 1.65
				drawing.Transparency = 0.78
				t12[player] = drawing
			end
		end

		local PlayerRemoving = Players.PlayerRemoving
		local u167 = t12
		local u168 = t13

		PlayerRemoving:Connect(function(p32)
			if u167[p32] then
				u167[p32]:Remove()
				u167[p32] = nil
			end

			if u168[p32] then
				u168[p32]:Destroy()
				u168[p32] = nil
			end
		end)

		local CharacterAdded = LocalPlayer.CharacterAdded
		local u170 = v145

		CharacterAdded:Connect(function()
			task.wait(0.5)
			u170()
		end)
		v171 = v79:Section({
			Title = "Murderer Tools",
			Icon = "axe",
			Opened = false,
		}):Tab({
			Title = "Murderer",
			Icon = "axe",
			Locked = false,
		})

		local t15 = {
			Title = "Auto Knife Throw",
		}
		local u173 = t1

		function t15.Callback(p33)
			u27 = p33
			u173.AutoKnifeThrow = p33
		end

		v171:Toggle(t15)

		local t16 = {
			Title = "Knife Throw Button",
		}

		local function u175()
			if not u86 then
				local ScreenGui = Instance.new("ScreenGui")

				ScreenGui.Name = "CircularKnifeButton"
				ScreenGui.ResetOnSpawn = false
				ScreenGui.Parent = u97:WaitForChild("PlayerGui")

				local Frame = Instance.new("Frame")

				Frame.Name = "KnifeBorder"
				Frame.Size = UDim2.fromOffset(108, 108)
				Frame.Position = UDim2.new(0.5, -54, 0.48, 0)
				Frame.BackgroundTransparency = 1
				Frame.Parent = ScreenGui

				local UIStroke = Instance.new("UIStroke")

				UIStroke.Thickness = 3.5
				UIStroke.Color = Color3.fromHex("#c026d3")
				UIStroke.Transparency = 0.15
				UIStroke.Parent = Frame

				local UICorner = Instance.new("UICorner")

				UICorner.CornerRadius = UDim.new(1, 0)
				UICorner.Parent = Frame
				u86 = Instance.new("ImageButton")
				u86.Name = "KnifeBtn"
				u86.Size = UDim2.fromOffset(92, 92)
				u86.Position = UDim2.new(0.5, -46, 0.5, -46)
				u86.BackgroundTransparency = 1
				u86.Image = "rbxassetid://80616591975760"
				u86.Parent = Frame

				local UICorner2 = Instance.new("UICorner")

				UICorner2.CornerRadius = UDim.new(1, 0)
				UICorner2.Parent = u86

				local MouseEnter = u86.MouseEnter
				local u371 = UIStroke

				MouseEnter:Connect(function()
					u98:Create(u86, TweenInfo.new(0.2, Enum.EasingStyle.Quint), {
						Size = UDim2.fromOffset(103.96, 103.96),
					}):Play()
					u371.Color = Color3.fromHex("#ff00ff")
					u371.Thickness = 5
				end)

				local MouseLeave = u86.MouseLeave
				local u373 = UIStroke

				MouseLeave:Connect(function()
					u98:Create(u86, TweenInfo.new(0.2, Enum.EasingStyle.Quint), {
						Size = UDim2.fromOffset(92, 92),
					}):Play()
					u373.Color = Color3.fromHex("#c026d3")
					u373.Thickness = 3.5
				end)
				u86.MouseButton1Click:Connect(function()
					if u99() == u97 then
						local v491 = u101()

						if v491 and u102(v491) then
							u100:Notify({
								Title = "Knife Thrown",
								Content = "Thrown at nearest player!",
								Duration = 1.5,
							})
						end

						return
					end

					u100:Notify({
						Title = "Error",
						Content = "You must be the murderer!",
						Duration = 2,
					})
				end)
				u103(Frame, u86, function()
					return u88
				end)

				return
			end
		end

		local u176 = v1

		function t16.Callback(p34)
			if not p34 then
				if u86 and u86.Parent then
					u86.Parent.Parent:Destroy()
					u86 = nil
				end

				u176:Notify({
					Title = "Knife Button",
					Content = "Knife Button Removed",
					Duration = 3,
				})

				return
			end

			u175()
			u176:Notify({
				Title = "Knife Button",
				Content = "Circular Knife Button Enabled!",
				Duration = 3,
			})
		end

		v171:Toggle(t16)
		t17 = {
			Title = "Lock Knife Button Position",
			Desc = "When locked, the Knife Throw button cannot be dragged",
		}

		local u178 = v1

		function t17.Callback(p35)
			u88 = p35
			u178:Notify({
				Title = "Knife Button Lock",
				Content = p35 and "Locked" or "Unlocked",
				Duration = 2,
			})
		end
	end

	v171:Toggle(t17)

	local t18 = {
		Title = "Hold Everyone Hostage",
	}
	local u180 = v56
	local u181 = LocalPlayer
	local u182 = v1
	local u183 = Players

	function t18.Callback()
		if u180() == u181 then
			for _, player in ipairs(u183:GetPlayers()) do
				if player ~= u181 and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
					player.Character.HumanoidRootPart.Anchored = true
					player.Character.HumanoidRootPart.CFrame = HumanoidRootPart.CFrame * CFrame.new(0, 0, -5)
				end
			end

			return
		end

		u182:Notify({
			Title = "Error",
			Content = "You must be the Murderer!",
			Duration = 3,
		})
	end

	v171:Button(t18)

	local v184 = v79:Section({
		Title = "Sheriff Tools",
		Icon = "siren",
		Opened = false,
	}):Tab({
		Title = "Sheriff",
		Icon = "siren",
		Locked = false,
	})
	local t19 = {
		Title = "Shoot Murderer Button",
	}

	local function u186()
		if not u85 then
			local ScreenGui = Instance.new("ScreenGui")

			ScreenGui.Name = "CircularShootButton"
			ScreenGui.ResetOnSpawn = false
			ScreenGui.Parent = u91:WaitForChild("PlayerGui")

			local Frame = Instance.new("Frame")

			Frame.Name = "ShootBorder"
			Frame.Size = UDim2.fromOffset(108, 108)
			Frame.Position = UDim2.new(0.5, -54, 0.65, 0)
			Frame.BackgroundTransparency = 1
			Frame.Parent = ScreenGui

			local UIStroke = Instance.new("UIStroke")

			UIStroke.Thickness = 3.5
			UIStroke.Color = Color3.fromHex("#c026d3")
			UIStroke.Transparency = 0.15
			UIStroke.Parent = Frame

			local UICorner = Instance.new("UICorner")

			UICorner.CornerRadius = UDim.new(1, 0)
			UICorner.Parent = Frame
			u85 = Instance.new("ImageButton")
			u85.Name = "ShootBtn"
			u85.Size = UDim2.fromOffset(92, 92)
			u85.Position = UDim2.new(0.5, -46, 0.5, -46)
			u85.BackgroundTransparency = 1
			u85.Image = "rbxassetid://127392555265340"
			u85.Parent = Frame

			local UICorner3 = Instance.new("UICorner")

			UICorner3.CornerRadius = UDim.new(1, 0)
			UICorner3.Parent = u85

			local MouseEnter = u85.MouseEnter
			local u362 = UIStroke

			MouseEnter:Connect(function()
				u92:Create(u85, TweenInfo.new(0.2, Enum.EasingStyle.Quint), {
					Size = UDim2.fromOffset(103.96, 103.96),
				}):Play()
				u362.Color = Color3.fromHex("#ff00ff")
				u362.Thickness = 5
			end)

			local MouseLeave = u85.MouseLeave
			local u364 = UIStroke

			MouseLeave:Connect(function()
				u92:Create(u85, TweenInfo.new(0.2, Enum.EasingStyle.Quint), {
					Size = UDim2.fromOffset(92, 92),
				}):Play()
				u364.Color = Color3.fromHex("#c026d3")
				u364.Thickness = 3.5
			end)
			u85.MouseButton1Click:Connect(function()
				local v481 = u93()

				if v481 then
					local v482 = u91.Character:FindFirstChild("Gun") or u91.Backpack:FindFirstChild("Gun")

					if not v482 then
						u94:Notify({
							Title = "Error",
							Content = "No gun equipped!",
							Duration = 2,
						})

						return
					end

					if v482.Parent ~= u91.Character then
						u91.Character.Humanoid:EquipTool(v482)
						task.wait(0.1)
					end

					local v483 = u95(v481)
					local Shoot = v482.Shoot
					local cFrame = CFrame.new(u91.Character.RightHand.Position)
					local v486 = (function(...)
						local t20 = { ... }

						t20.n = select("#", ...)

						return t20
					end)(CFrame.new(v483))

					Shoot:FireServer(cFrame, unpack(v486, 1, v486.n))

					return
				end

				u94:Notify({
					Title = "Error",
					Content = "No murderer found!",
					Duration = 2,
				})
			end)
			u96(Frame, u85, function()
				return u87
			end)

			return
		end
	end

	local u187 = v1

	function t19.Callback(p36)
		if not p36 then
			if u85 and u85.Parent then
				u85.Parent.Parent:Destroy()
				u85 = nil
			end

			u187:Notify({
				Title = "Shoot Button",
				Content = "Shoot Button Removed",
				Duration = 3,
			})

			return
		end

		u186()
		u187:Notify({
			Title = "Shoot Button",
			Content = "Circular Shoot Button Enabled!",
			Duration = 3,
		})
	end

	v184:Toggle(t19)

	local t21 = {
		Title = "Lock Shoot Button Position",
		Desc = "When locked, the Shoot button cannot be dragged",
	}
	local u189 = v1

	function t21.Callback(p37)
		u87 = p37
		u189:Notify({
			Title = "Shoot Button Lock",
			Content = p37 and "Locked" or "Unlocked",
			Duration = 2,
		})
	end

	v184:Toggle(t21)

	local t22 = {
		Title = "Auto Shoot Murderer",
	}
	local u191 = t1

	function t22.Callback(p38)
		u26 = p38
		u191.AutoShoot = p38
	end

	v184:Toggle(t22)

	local t23 = {
		Title = "Aimbot",
		Desc = "Silent aim + camera lock on murderer",
	}
	local u193 = t1
	local u194 = v1

	function t23.Callback(p39)
		u29 = p39
		u193.Aimbot = p39
		u194:Notify({
			Title = "Aimbot",
			Content = p39 and "Enabled" or "Disabled",
			Duration = 2,
		})
	end

	v184:Toggle(t23)

	local t24 = {
		Title = "Shoot Offset",
		Desc = "Recommended: 2.8 (0-8)",
	}

	t24.Value = tostring(n3)
	t24.InputIcon = "target"
	t24.Type = "Number"
	t24.Placeholder = "Enter a number..."

	local u197 = v1

	function t24.Callback(p40)
		local num = tonumber(p40)

		if not num then
			u197:Notify({
				Title = "Error",
				Content = "Invalid number!",
				Duration = 2,
			})

			return
		end

		n3 = math.clamp(num, 0, 8)
		u197:Notify({
			Title = "Shoot Offset",
			Content = "Set to " .. n3,
			Duration = 1.5,
		})
	end

	v184:Input(t24)

	local t25 = {
		Title = "Ping Multiplier",
		Desc = "Adjust for high ping (0.5-3)",
	}

	t25.Value = tostring(n4)
	t25.InputIcon = "gauge"
	t25.Type = "Number"
	t25.Placeholder = "Enter a number..."

	local u200 = v1

	function t25.Callback(p41)
		local num = tonumber(p41)

		if not num then
			u200:Notify({
				Title = "Error",
				Content = "Invalid number!",
				Duration = 2,
			})

			return
		end

		n4 = math.clamp(num, 0.5, 3)
		u200:Notify({
			Title = "Ping Multiplier",
			Content = "Set to " .. n4,
			Duration = 1.5,
		})
	end

	v184:Input(t25)

	local t26 = {
		Title = "Auto Get Dropped Gun",
	}
	local u202 = t1
	local u203 = v1

	function t26.Callback(p42)
		u28 = p42
		u202.AutoGetGun = p42
		u203:Notify({
			Title = "Auto Get Gun",
			Content = p42 and "Enabled" or "Disabled",
			Duration = 3,
		})
	end

	v184:Toggle(t26)

	local t27 = {
		Title = "Get Dropped Gun Button",
		Desc = "Show draggable Get Gun button on screen",
	}
	local u205 = t1
	local u206 = v1

	function t27.Callback(p43)
		u205.GetGunButton = p43

		if not p43 then
			removeGetGunButton()
			u206:Notify({
				Title = "Get Gun Button",
				Content = "Button removed",
				Duration = 3,
			})

			return
		end

		createGetGunButton()
		u206:Notify({
			Title = "Get Gun Button",
			Content = "Get Gun button enabled!",
			Duration = 3,
		})
	end

	v184:Toggle(t27)

	local t28 = {
		Title = "Lock Get Gun Button Position",
		Desc = "When locked, the Get Gun button cannot be dragged",
	}
	local u208 = t1
	local u209 = v1

	function t28.Callback(p44)
		u36 = p44
		u208.GetGunButtonLocked = p44
		u209:Notify({
			Title = "Get Gun Button Lock",
			Content = p44 and "Locked" or "Unlocked",
			Duration = 2,
		})
	end

	v184:Toggle(t28)

	local t29 = {
		Title = "Get Dropped Gun",
	}
	local u211 = v69
	local u212 = v1

	function t29.Callback()
		u211()
		u212:Notify({
			Title = "Get Gun",
			Content = "Attempted to pick up dropped gun.",
			Duration = 3,
		})
	end

	v184:Button(t29)
end

local v213 = v79:Section({
	Title = "Troll",
	Icon = "skull",
	Opened = false,
}):Tab({
	Title = "Troll Tools",
	Icon = "skull",
	Locked = false,
})
local t30 = {
	Title = "Fling Sheriff",
}
local u215 = v58
local u216 = n8
local u217 = v1

function t30.Callback()
	local v438 = u215()

	if v438 then
		u216(v438)
		u217:Notify({
			Title = "Fling",
			Content = "Sheriff has been flung!",
		})
	end
end

v213:Button(t30)

local t31 = {
	Title = "Fling Murderer",
}
local u219 = v56
local u220 = n8
local u221 = v1

function t31.Callback()
	local v439 = u219()

	if v439 then
		u220(v439)
		u221:Notify({
			Title = "Fling",
			Content = "Murderer has been flung!",
		})
	end
end

v213:Button(t31)

local t32 = {
	Title = "Anti Fling",
	Desc = "Prevents you from being flung by others",
}
local u223 = t1

local function u224(p45)
	if not p45 then
		if u75 then
			u75:Disconnect()
			u75 = nil
		end

		return
	end

	if u75 then
		u75:Disconnect()
	end

	u75 = u76.RenderStepped:Connect(function()
		if u9 and HumanoidRootPart then
			if HumanoidRootPart.Velocity.Magnitude > 100 then
				HumanoidRootPart.Velocity = Vector3.zero
			end

			return
		end
	end)
end

local u225 = v1

function t32.Callback(p46)
	u32 = p46
	u223.AntiFling = p46
	u224(p46)
	u225:Notify({
		Title = "Anti Fling",
		Content = p46 and "Enabled" or "Disabled",
		Duration = 2,
	})
end

v213:Toggle(t32)
v79:Divider()

local v226 = v79:Tab({
	Title = "Settings",
	Icon = "settings",
	Locked = false,
})
local t33 = {
	Title = "Keybind",
	Desc = "Keybind to open ui",
	Value = "G",
}
local u228 = v79

function t33.Callback(p47)
	u228:SetToggleKey(Enum.KeyCode[p47])
end

v226:Keybind(t33)

local t34 = {
	Title = "Anti AFK",
	Desc = "Prevents being kicked for idling",
	Default = true,
}
local u230 = t1
local u231 = v1

function t34.Callback(p48)
	u33 = p48
	u230.AntiAFK = p48
	u231:Notify({
		Title = "Anti AFK",
		Content = p48 and "Enabled" or "Disabled",
		Duration = 2,
	})
end

v226:Toggle(t34)

local t35 = {
	Title = "Transparent Button Design",
	Desc = "Sleek glassmorphism effect for on-screen buttons",
}
local u233 = t1
local u234 = t2
local u235 = v39
local u236 = v1

function t35.Callback(p49)
	u37 = p49
	u233.TransparentButtons = p49

	for _, v in pairs(u234) do
		u235(v)
	end

	u236:Notify({
		Title = "Button Style",
		Content = p49 and "Transparent (Glass) enabled" or "Solid style restored",
		Duration = 3,
	})
end

v226:Toggle(t35)

local t36 = {
	Title = "Save Config",
	Desc = "Clipboard not available in this executor",
}
local u238 = v1

function t36.Callback()
	u238:Notify({
		Title = "Info",
		Content = "Clipboard functions (getclipboard/setclipboard) are not supported in Xeno. Config saving disabled.",
	})
end

v226:Button(t36)

local t37 = {
	Title = "Load Config",
	Desc = "Clipboard not available in this executor",
}
local u240 = v1

function t37.Callback()
	u240:Notify({
		Title = "Info",
		Content = "Clipboard functions are not supported in Xeno.",
	})
end

v226:Button(t37)

local v241 = v79:Tab({
	Title = "Themes",
	Icon = "paintbrush",
	Locked = false,
})
local t38 = {
	Title = "Select Theme",
	Desc = "Select Gui Theme",
	Values = {
		"Cyber Neon",
		"Neon",
		"Halloween",
		"Crimson",
		"Ocean",
		"Dark",
	},
	Value = "Cyber Neon",
}
local u243 = v1

function t38.Callback(p50)
	u243:SetTheme(p50)
end

v241:Dropdown(t38)

local spawn6 = task.spawn
local u245 = v58
local u246 = LocalPlayer
local u247 = v56
local u248 = v63

spawn6(function()
	while task.wait(0.08) do
		if u26 and u245() == u246 then
			local v447 = u247()

			if v447 and v447.Character then
				local Gun = u246.Character:FindFirstChild("Gun")

				if not Gun and u246.Backpack:FindFirstChild("Gun") then
					u246.Character.Humanoid:EquipTool(u246.Backpack.Gun)
					task.wait(0.1)
					Gun = u246.Character:FindFirstChild("Gun")
				end

				if Gun then
					local v449 = u248(v447)
					local Shoot = Gun.Shoot
					local cFrame = CFrame.new(u246.Character.RightHand.Position)
					local v452 = (function(...)
						local t39 = { ... }

						t39.n = select("#", ...)

						return t39
					end)(CFrame.new(v449))

					Shoot:FireServer(cFrame, unpack(v452, 1, v452.n))
				end
			end
		end
	end
end)

local spawn7 = task.spawn
local u250 = v56
local u251 = LocalPlayer
local u252 = v61
local u253 = v63

spawn7(function()
	while task.wait(1.1) do
		if u27 and u250() == u251 then
			local Knife = u251.Character:FindFirstChild("Knife")

			if not Knife and u251.Backpack:FindFirstChild("Knife") then
				u251.Character.Humanoid:EquipTool(u251.Backpack.Knife)
				task.wait(0.2)
				Knife = u251.Character:FindFirstChild("Knife")
			end

			local v458 = u252()

			if v458 and Knife then
				local v459 = u253(v458)
				local KnifeThrown = Knife.Events.KnifeThrown
				local cFrame = CFrame.new(u251.Character.RightHand.Position)
				local v462 = (function(...)
					local t40 = { ... }

					t40.n = select("#", ...)

					return t40
				end)(CFrame.new(v459))

				KnifeThrown:FireServer(cFrame, unpack(v462, 1, v462.n))
			end
		end
	end
end)

local DescendantAdded = workspace.DescendantAdded
local u255 = v69

DescendantAdded:Connect(function(p51)
	if u28 and p51.Name == "GunDrop" then
		task.wait(0.5)
		u255()
	end
end)

local spawn8 = task.spawn
local u257 = LocalPlayer

spawn8(function()
	task.wait(0.5)

	local ToolScriptsHub = u257.PlayerGui:FindFirstChild("ToolScriptsHub")

	if ToolScriptsHub then
		local MainFrame = ToolScriptsHub:FindFirstChild("MainFrame")

		if MainFrame then
			local ScrollingFrame = MainFrame:FindFirstChild("ScrollingFrame")

			if ScrollingFrame then
				ScrollingFrame.CanvasSize = UDim2.new(0, 0, 0, ScrollingFrame.AbsoluteWindowSize.Y * 1.3)
			end
		end
	end
end)
u23 = false
print("Zuri Hub Loaded")
