

local Players = game:GetService("Players")
local Debris = game:GetService("Debris")

local DAMAGE = 25
local RANGE = 500
local FIRE_RATE = 0.2

local function createGun(player)
    local backpack = player:WaitForChild("Backpack")

    if backpack:FindFirstChild("Gun") then return end

    local gun = Instance.new("Tool")
    gun.Name = "Gun"
    gun.RequiresHandle = true
    gun.CanBeDropped = false

    local handle = Instance.new("Part")
    handle.Name = "Handle"
    handle.Size = Vector3.new(1, 1, 3)
    handle.Color = Color3.fromRGB(40, 40, 40)
    handle.Parent = gun

    local lastShot = 0

    gun.Activated:Connect(function()
        local now = os.clock()
        if now - lastShot < FIRE_RATE then return end
        lastShot = now

        local character = player.Character
        if not character then return end

        local head = character:FindFirstChild("Head")
        if not head then return end

        local direction = head.CFrame.LookVector * RANGE

        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.FilterDescendantsInstances = {character}

        local result = workspace:Raycast(
            head.Position,
            direction,
            params
        )

        if result then
            local model = result.Instance:FindFirstAncestorOfClass("Model")
            local humanoid = model and model:FindFirstChildOfClass("Humanoid")

            if humanoid and model ~= character then
                humanoid:TakeDamage(DAMAGE)
            end
        end
    end)

    gun.Parent = backpack
end

Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function()
        task.wait(1)
        createGun(player)
    end)
end)

print("SHOOTING GAME STARTED!")
