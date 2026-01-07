// Scripts/Core/PlayerController.cs
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    [SerializeField] float moveSpeed = 5f;
    [SerializeField] float rotateSpeed = 120f;

    IInputProvider input;

    void Awake()
    {
        // در PC از KeyboardInput استفاده کن؛ در کنسول‌ها Adapter مربوطه را تزریق کن
        input = new KeyboardInput();
    }

    void Update()
    {
        Vector2 move = input.GetMoveAxis(); // x: چپ/راست، y: جلو/عقب
        float turn = input.GetTurnAxis();   // چرخش افقی

        Vector3 forwardMove = transform.forward * move.y * moveSpeed * Time.deltaTime;
        Vector3 strafeMove  = transform.right   * move.x * moveSpeed * Time.deltaTime;
        transform.position += forwardMove + strafeMove;

        transform.Rotate(0f, turn * rotateSpeed * Time.deltaTime, 0f);
    }
}

// Scripts/Systems/Input/IInputProvider.cs
public interface IInputProvider
{
    Vector2 GetMoveAxis();
    float GetTurnAxis();
}

// Scripts/Systems/Input/KeyboardInput.cs
using UnityEngine;

public class KeyboardInput : IInputProvider
{
    public Vector2 GetMoveAxis()
    {
        float x = Input.GetAxis("Horizontal"); // A/D یا ←/→
        float y = Input.GetAxis("Vertical");   // W/S یا ↑/↓
        return new Vector2(x, y);
    }

    public float GetTurnAxis()
    {
        // ماوس یا محور افقی جداگانه
        return Input.GetAxis("Mouse X");
    }
}
// Source/MyGame/MyGameModeBase.h
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "MyGameModeBase.generated.h"

UCLASS()
class AMyGameModeBase : public AGameModeBase
{
    GENERATED_BODY()
public:
    AMyGameModeBase();
};

// Source/MyGame/MyGameModeBase.cpp
#include "MyGameModeBase.h"
#include "UObject/ConstructorHelpers.h"
#include "GameFramework/PlayerController.h"

AMyGameModeBase::AMyGameModeBase()
{
    // می‌توانی DefaultPawnClass و HUDClass را اینجا ست کنی
}

// Source/MyGame/PlayerPawn.h
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Pawn.h"
#include "PlayerPawn.generated.h"

UCLASS()
class APlayerPawn : public APawn
{
    GENERATED_BODY()

public:
    APlayerPawn();

protected:
    virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;

private:
    void MoveForward(float Value);
    void MoveRight(float Value);
    void Turn(float Value);
};

// Source/MyGame/PlayerPawn.cpp
#include "PlayerPawn.h"
#include "GameFramework/FloatingPawnMovement.h"

APlayerPawn::APlayerPawn()
{
    UFloatingPawnMovement* Movement = CreateDefaultSubobject<UFloatingPawnMovement>(TEXT("Movement"));
    AutoPossessPlayer = EAutoReceiveInput::Player0;
}

void APlayerPawn::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    PlayerInputComponent->BindAxis("MoveForward", this, &APlayerPawn::MoveForward);
    PlayerInputComponent->BindAxis("MoveRight", this, &APlayerPawn::MoveRight);
    PlayerInputComponent->BindAxis("Turn", this, &APlayerPawn::Turn);
}

void APlayerPawn::MoveForward(float Value)
{
    AddMovementInput(GetActorForwardVector(), Value);
}

void APlayerPawn::MoveRight(float Value)
{
    AddMovementInput(GetActorRightVector(), Value);
}

void APlayerPawn::Turn(float Value)
{
    AddActorLocalRotation(FRotator(0.f, Value, 0.f));
}
