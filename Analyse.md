# Analyse
In de analyse fase wordt het project gepland. Hier wordt gekeken wat het systeem moet kunnen, en waar het systeem uit wordt opgebouwd. Dit kan worden gedaan door klasse- en component diagrammen, maar ook door use case diagrammen.

## Diagrammen
### Use case diagram

<details>
    <summary>PlantUML code</summary>

```plantuml
@startuml Use case diagram voor de robotarm

title Use case diagram voor de robotarm

:Gebruiker:


package "Robot arm" {
    (Beweeg naar positie)
    (Initialiseer)

}

rectangle {
    (Beweeg robotarm)
    (Kalibreren)

    :Gebruiker: - (Beweeg robotarm)
    :Gebruiker: - (Kalibreren)
}

(Beweeg robotarm) - (Beweeg naar positie)
(Kalibreren) <.. (Initialiseer) : <<include>>



@enduml
```
</details>

![Gerenderde representatie van het ontwerp](https://www.plantuml.com/plantuml/img/ZP112i8m44NtSuh1bLte0KefnOs8Ey43JDjF2RQ9J5DTY7TtYWgr8fX58CbxCpzJz54q3btBnnvSYMsraqQbuqi8oZLOGnaCweYYYot-0TCjIXtS2PeIqLcgapJWnM44s8W5tuXjBJUu0Wrx4ULpw5rqI9ulEsy7QLqFQ49q9r9KKNnZ2JxbTzkNk3UfL2YyQUFD90olVbWpPbh3EdyvapgVqQScP-lrx1-SSfOvNxL3ZJotqL01Nzlq7m00)

#### Gedetailleerde use case diagram

<details>
    <summary>PlantUML code</summary>

```plantuml
@startuml Use case diagram voor de robotarm

title Use case diagram voor de robotarm

:Gebruiker:

package Logger {
    (Log tekst)
    (Log informatie)
    (Log debug)
    (Log waarschuwing)

    (Log tekst) <.. (Log informatie) : <<include>>
    (Log tekst) <.. (Log debug) : <<include>>
    (Log tekst) <.. (Log waarschuwing) : <<include>>
}

rectangle {

    (Servo's kalibreren)
    (Noodstop)
    (Opdracht toevoegen aan wachtrij)
    (Beweeg naar positie in tijd)
    (Beweeg naar //Park//)
    (Beweeg naar //Ready//)
    (Beweeg naar //Straight up//)
    (Initialiseer)

    :Gebruiker: - (Opdracht toevoegen aan wachtrij)
    :Gebruiker: - (Servo's kalibreren)
    :Gebruiker: - (Noodstop)
    
    (Beweeg naar positie in tijd) ..> (Opdracht toevoegen aan wachtrij) : <<include>>
    (Beweeg naar positie in tijd) <.. (Beweeg naar //Park//) : <<extend>>
    (Beweeg naar positie in tijd) <.. (Beweeg naar //Ready//) : <<extend>>
    (Beweeg naar positie in tijd) <.. (Beweeg naar //Straight up//) : <<extend>>
    (Beweeg naar //Park//) ..> (Initialiseer) : <<include>>

    (Servo's kalibreren)  <.. (Initialiseer) : <<include>>
}

@enduml
```
</details>

![Gerenderde representatie van het ontwerp](https://www.plantuml.com/plantuml/img/hLJ1JiCm3BtdAtm33hJtQPecBWW90MBY0zp6P5dRf7BI3JJnxrXROMjfsOJeePATv-VdvxJp495ZKvNm4WXob9UsQ1WhM7lFe0dOPrv0bLBHnfBE0KvkAUF65iGJfMhC2pG4zzuOOjWgaETI8eXKX7XrYArxzLnXj7IKr9GrvYZU87B8byt6EadtoM2Q93_8O0BJgNLvsMYQpSPBzgtEHNU4z8e-b6BA8peZXcrRbGlYjRy8K61fCoOcruxruBqEqTTj-5XhndmP8NfQUpBa0D59FycnNRMe6zeG6N2Y0ceVh0mgCqEqAps0IDCdv29D1u-U2VNxoDaYCbeZOfhw6t7df9iC4OYuNS7Hnk7wp15wDMFsz61Tiqvx0KaoEoreQEc_ikwkmQ33EofwY-JqNvc-5l8FLDtzdI0ypB0phRFddaEZLnhsAdwhbQzZBWhah_C9)

### Component diagram

<details>
    <summary>PlantUML code</summary>

```plantuml
@startuml Component diagram voor de robotarm

title Component diagram voor de robotarm

skinparam Linetype ortho
skinparam componentStyle uml2

component "Robot arm" as Robotarm
interface ISerial

component "ROS-control-node" as C_ROS {
    component Application
}

component "ROS-driver-node" as D_ROS {
    component Driver
}


interface IROS

Robotarm - ISerial
Driver - IROS
ISerial )-# Driver

IROS )- Application

@enduml
```
</details>

![Gerenderde representatie van het ontwerp](https://www.plantuml.com/plantuml/img/ZP1DIWD148NtTOeYhbpCnXD4aeqW29a3I6UwrCAUggQc38JWtQsEJdxGXRryzRsFHoydJ-OVOy6LZbM5n35pUhKquaxLC1EQRZMe4S3P2_sBdDvPQcgtHnRoVILKypUzE0opflTzM6F37S0fnCMcoJ1i2qmJRcOrYvEzf87meIVZLAvBJtqtgBXfwKGp7RkhvuZn01ZlpDxNMdX8pYhm-KkIZNTaPyVwJyVwIBNwvQuW0UR1s9s6VjCjQCHFYhVTpUo1TeZWQXiiINBypXS0)

**Application:**
De application biedt een interface voor de gebruiker aan om commando's naar de driver te kunnen sturen. De applicatie vertaald de input van de gebruiker naar berichten die de Driver accepteerd.

**Driver:**
De driver vertaald te berichten vanuit de applicatie naar commando's die de robot arm aansturen. Hiernaast zorgt de driver ervoor dat de hardware van de robot arm niet beschadigd kan raken door foutieve commando's.

**Robot arm:**
Dit is de gegeven software die op de hardware van de robot arm draait. Dit is een gegeven en niet ontwikkeld tijdens dit project.

**IROS:**
IROS wordt aangeboden door de Driver. In deze interface zitten de berichten die de Driver nodig heeft om de robot arm aan te sturen.
Deze berichten zijn:
- EmerencyStop: Stopt de huidige beweging van de robot arm stil en het programman accepteerd hierna ook geen nieuwe berichten meer.
- EndProgram: Stopt de executie van het programma op een gecontroleerde manier.
- Config: Past de huidige configuratie aan van de robot arm.
- Move: Beweegt de robot arm naar een nieuwe positie.

Zie hoofdstuk [Messages](#Messages) voor meer informatie over de inhoud van de berichten.

**ISerial:**
De aangeboden interface van de robot arm, hiermee kunnen er commando's naar de robot arm gestuurd worden. De interface beidt toegang tot onderandere de beweging en offset van de vrijheidsgraden, hiernaast biedt deze interface meer functionaliteiten aan welke niet gebruikt worden door de Driver. Verdere informatie over de robot arm en deze overige functionaliteiten kan [hier](www.lynxmotion.com/images/data/lynxmotion_ssc-32u_usb_user_guide.pdf) gevonden worden.

### Domein diagram

<details>
    <summary>PlantUML code</summary>

```plantuml
@startuml Domein model voor de robotarm

title Domein model voor de robotarm

class "Robot arm" as Robotarm
{
    Vrijheidsgraden
    Bewegingslimieten
}

class Applicatie {
    Motion planner
}

class Configuratiebestand {
    Grenzen van vrijheidsgraden
    Kalibratiewaarden
}

Robotarm - Applicatie
Applicatie - Configuratiebestand

@enduml
```
</details>

![Gerenderde representatie van het ontwerp](https://www.plantuml.com/plantuml/img/XL2x3i8m3Dpp5HOx_r0U4WDYwS3k4bEC4hjoKf10_3k1Ki5G2KjUpdU-iwkKqN8V0wmr4Wj4zHJWechW2KmRBOJeNEOSw1_f430bcDKl00eo0qnGZ-ExWr9xu_E9sAVMq9EyiILTgMLfK-38b0lw69SjkYxm0JCJ3FgTPbQ1Bg08sPUuKZboszkBsb0vI_n7iJ6I6mbSiFI4-nO3Ds_T5T7yu3wcXlbF1FUJPZxbw5n5uiixdm00)

### Class diagram

<details>
    <summary>PlantUML code</summary>

```plantuml
@startuml Class diagram voor de robotarm

title Class diagram voor de robotarm

skinparam linetype ortho

package Application {

    interface IRosNode {

    }

    note top
        Dit is de high level interface die 
        aangeroepen wordt via het ROS systeem
    end note

    class MovementService {

    }

    enum LogLevel {
        DEBUG
        INFO
        WARNING
    }

    class Logger {
        + log (text : string, logLevel : LogLevel) : bool
    }

    ' TODO(Gerrit): Add note about mutex lock and that kind of stuff
    

    package Driver {
        interface IDriver {
            + setJointAngle(joint : Joints, degrees : int, speedInPercent : float) : void
            + setTimeToComplete(timeInMs : int) : void
            + sendCommando(isSendingMove : bool) : bool
            + resetQueue() : void
            + getProgressInPercent() : float
            + emergencyStop() : void
            + getMinAngle(joint : Joints) : int
            + getMaxAngle(joint : Joints) : int
        }


        note bottom
            OTHER: De arm is in een niet-gedefinieerde positie
            READY: De arm is in een positie van waar deze snel kan bewegen
            PARK: De arm is in een positie waar deze veilig kan uitschakelen
            STRAIGHT_UP: De arm staat volledig rechtop
        end note

        enum Joints {
            BASE
            SHOULDER
            ELBOW
            WRIST_UP_DOWN
            GRIPPER
            WRIST_ROTATE
        }

        class HighLevelDriver {
            - currentPosition : int[]
            - goalPosition : int[]
        }

        class LowLevelDriver {
            - minPwm : int[]
            - maxPwm : int[]
            - message : string

            + setJointPwm(joint : Joints, pwm : int, speed = 65535 : int) : void
            + setTimeToComplete(timeInMs : int) : void
            + setPositionOffset(joint : Joints, offset : int) : bool
            + sendCommand() : bool
            + resetCommand() : void
            + emergencyStop() : void
            + getMinPwm(joint : Joints) : int
            + getMaxPwm(joint : Joints) : int
        }

        RobotArmPosition "- currentRobotArmPosition" - HighLevelDriver
        HighLevelDriver - "- currentRobotArmState" RobotArmStates
        IDriver <|-- HighLevelDriver
        HighLevelDriver --> "- lowLevelDriver" LowLevelDriver
        HighLevelDriver .> Joints
        LowLevelDriver .> Joints
    }

    IRosNode --> "- service" MovementService
    IRosNode -> "- Driver" IDriver
    Logger -> "- currentLogLevel" LogLevel 
}

@enduml
```
</details>

![Gerenderde representatie van het ontwerp](https://www.plantuml.com/plantuml/img/dLRRRjiu47ttLmpyKWUDzwN8FWHjKQLs7RMEvSeEWg9O58mqbhccI86ab6Ix_VUEBfOb-PAsUZ4lPyvSE3pcEsEPjcaiuBrWna38MQHP39bI6a84hUuL8U9Upt8hy5cKsN2Pi7nFS8dsAK5GsgvLhvUmOCCY12T910-OvKh2zruFwEFIebwn0C7rbPafOgnsVfG_Kba4gv9YadyZRe6RtFMQHsiGcA5eq8GSeSOo9YFK2XEKyA1qQ27Z3DPemVSMO9wCHOmBDCgmS5Kw3OfKRrI6CKgxG9tne1iOoZI6gOgcHG3VT_6DhsudzSoTVV3goPtZpzpPfCbIUY8QYhD1yXA4Yc1WyT729HYhkOpEyxNIssNj-8p6zqg99kSBM7eZRp11hRazkmGdB7C3TgzI2t5AjCGLR81HrdRDBD3HXQ1Mv2bThGgIacfxSYFDirQ0ZNFRsoiJC6W_Ae8vCX8u-3SVKgp5aZcduuiqeg4Lcf-3IH13LyvH1rZWLa8ncoUNAHxkCozvZ4lrNiM9G8i3IrDNtbHqHyraI1On9Qq6t2neIbND3xcgOQkMEpkDvF1pYYaEZZ17QETQKKB6r3aKs2AB3fXQIaSeWwS5TVK9nXik3vNkhCpn09uz_WgUUgGU5qr1rzUgkCNdBQ_7_YMCg6Dqd5ysBW7f2acETXXXY2jEGzHq1nDbkENOClV7pkZB0VCA2ncZsyXOBX__8HX93RsXfNjyG2fCYshk-9zECErOCkI2HmLFogq9rco3eaEsMFgEExbUVhkTrvoaWTJ-cH82GxBN6AoROjEMXNA5hdrPsaxBNpcBSTlVjNSx7Otzrk9uUkNTjLRkV7UHn_HjvDtDMZiJtvtFE_ObslUMpdBSFDJji1IKQvB6GXyENiuX1AdMrAJpeewanaMFVFsdWueK4qSXUpwdwk6KovZB-KDyn5FC7aziqhtAHMWhXBqZIaCCUpgJR5ahZO4tyFV5nQkBPvJY3mMcBgYtMj5iBnfLBEz83gXDGwK6fmIfYJaGos-ep7xPJcdCy-X6O_Zvuy3HSTr4_RhrkbjzEkXErzOqtMuU7k1PM6Qn3wsfsVqDLvQl_n_-XflXszoHQFLrlzFdHwt_UblLfqPqBaWRK5MjVWLLpatvzkXt7oCTS87T1kWs8gjU5YMWAjdsxT3VFLzwvFuTTHwz1dy2)

### Protocol state diagram

<details>
    <summary>PlantUML code</summary>

```plantuml
@startuml

title Protocol state machine for the robot arm driver\n

mainframe <b>stm</b> Robot arm {protocol}

[*] --> DefaultPosition 

DefaultPosition --> Idle : [Initialiseren klaar & arm in start positie]
Idle --> DefaultPosition : [Nieuwe configuratie | Einde programma] 
Move --> DefaultPosition : [Einde programma] 
Idle --> Move : [Valide commando ontvangen]\n\
[Arm in positie]
Move --> Idle : [Arm in positie]

Idle --> EmergencyStop : [Emergency stop command received]
Move --> EmergencyStop : [Emergency stop command received]



EmergencyStop --> [*]

@enduml
```
</details>

![Gerenderde representatie van het ontwerp](https://www.plantuml.com/plantuml/img/bL8zJyD03DtzApmn85NigAgAH8SEe0eabZR3DUUq9t9sv3X52FZlkA4DK63WndVlo-URjXRKkbm3MBAQSA5YKagDVc64EPJRn8ILADgMK6KjXa4pHaqxqXK3v92uqf09n-j9QtbyiPxWtK1yQGwMRm3Bym97embUKnMwsXRI9al2272Ax5dpw8KkSJbdnqATMb9YVAn3K3phlHDZFm0slOuAw3M_HRZFRQBkYR0KhjAcq-02VCLPuaZe9JS-Gmu5meti_lJuoHuIUvbJ7hngtCVuFKT1OTi5tX0NArx1ykgZzz1uI3kEUqhuJ9XbKlSfd-zDchxD4V1dSEGGYKeb-NRY5_F_I_ry5-rjV840K-BeN-OT)

De bovenstaande diagram beschrijft de toestand van de robot arm zoals te zien vanaf buitenaf.

**DefaultPosition:**
Positie van de robot arm bij het instellen van de configuratie en afsluiten van het systeem. Gaat altijd naar Idle nieuwe configuratie is verwerkt.

**Idle:**
De arm is klaar met bewegen, de arm verwerkt nieuwe berichten wanneer deze binnen komen. Ook kan er een nieuwe configuratie worden ingesteld.

**Move:**
Er is een valide commando ontvangen en de arm begint met bewegen. Wanneer de arm in de gewenste positie is aangekomen gaat deze terug naar de Idle toestand. Indien er een nieuwe configuratie wordt ontvangen tijdens het bewegen gaat de toestand over naar configuratie.

**EmergencyStop:**
De robot is gestopt met bewegen en kan niet langer nieuwe commando's ontvangen. Deze staat wordt geactiveerd door een Emergency stop commando. 


### State diagram

<details>
    <summary>PlantUML code</summary>

```plantuml
@startuml

title State machine for the robot arm driver\n

' skinparam linetype ortho

mainframe <b>stm</b> Robot arm

Configure : Entry : getNewConfig()
Configure : Do : setNewConfig()
Configure : Exit : setToInitPos()

Move : Do : moveToNextPos()

EmergencyStop : Entry : emergencyStop()

End : Entry : setToInitPos()
End : Do : moveToNextPos()


[*] --> Configure

note right of Configure
    * Stuur configuratiewaarden voor de assen op
end note

Configure --> Idle : ConfigSet
Idle --> Configure : Message = NewConfig

Idle --> Move : Message = NewMove
Move --> Move : Message = NewMove
Move --> Idle : Arm = TargetPos
Move --> Configure : Message = NewConfig

Idle --> End : Message = EndProgram
Move --> End : Message = EndProgram

Idle -> EmergencyStop : Message = EmergencyStop
Move -> EmergencyStop : Message = EmergencyStop

End --> [*]
EmergencyStop --> [*]

@enduml
```
</details>

![Gerenderde representatie van het ontwerp](https://www.plantuml.com/plantuml/img/ZPCzRy9038Pt_mflRP6gxXKWgfQ10OGAMzlX82OvDNUExXm-_dqT4aX0RKM6VFXzOZkldL4K4wHqEO1OoGaNOeJGcNLcFU660qf667Z5WYOuJ8BTKlZq07SOlwqlJ30ESuNbK11oa8m1dB5-em9XVpMCulfFgo6-dv80lBBVsBGCXCyuzX8EUar9PhIhbVk72-IDzHJ_riTxApMnv8ctCkUe14nvUtxRwVsIPxG_YMD78IM_FYo4YquRr8qVGPzqvAiQjVXx1VZeVU7Zun3FhG9uLdU3JJD1tdG4rAEdvfTbm7KJDM9fPqn8oEEMTH89eObHdxW0qi9LigwNLQr9abVVN0SN970CN7IXyfHYD2dX0C-MGaislbr0LQmsz3QYwUD5LsQ0IwEMLhQq-ktTr1QtZ3xF0wUwNMssVvWcaJ9N0-_GNQL9UZj_t86g2HttrLQTeZ3ISUbFzWC0)

**Configure:**
Begin toestand van het programma. De vooraf opgeslagen configuratie wordt hier ingeladen en gestuurd naar de robot arm. Hierna zal de arm worden verplaatst naar de park positie met een halve snelheid. Wanneer er een nieuwe configuratie binnenkomt komt wordt de toestand opnieuw binnen gegaan. Mocht het voorkomen dat de robot arm spanning verliest, kan met deze toestand de configuratie weer worden hersteld.

**Idle:**
Wanneer de arm klaar is met bewegen zal deze in de Idle toestand verkeren, de arm onderneemd geen verdere acties. Er wordt gewacht tot er een nieuw commando wordt ontvangen. Dit mag zowel een move als configuratie commando zijn.

**Move:**
Bij een nieuw move commando komt het programma in deze toestand. Move beweegd de robot arm naar de nieuwe positie. Wanneer de arm in de vereiste positie is aangekomen zal het programma terug vallen in de Idle toestand.
Bij een nieuwe move zal de arm opnieuw beginnen met de Move toestand. Bij een nieuwe configuratie zal de beweging stoppen en zal er een overgang plaats vinden naar de Configure toestand.

**EmergencyStop:**
Het programma benaderd deze toestand wanneer een emergency stop commando wordt ontvangen. De arm wordt per direct stil gezet in zijn huidige positie. Hierna zal de arm ook geen nieuwe commando's meer kunnen ontvangen. Deze toestand is bedoelt voor noodgevallen.

**End:**
Om het programma te stoppen kan er een end program commando worden aangeroepen. Het programma zal dan deze toestand binnen gaan. In deze toestand zal de robot arm terug gaan naar de park positie met een halve snelheid.

## QoS

### Performance (Timeliness)

Beschrijving | Required QoS | Behaald
-|-|-
Als de ­robotarm naar een locatie (een set van samen­ gestelde servohoeken 1 ) wordt gestuurd moet deze binnen 2,3 seconden worden bereikt. | T <= 2.3 sec | X

### Safety

Beschrijving | Required QoS | Behaald
-|-|-
Wanneer de noodstop wordt aangeroepen stopt de arm binnen 100 milliseconden. | T <= 100 ms | X
De noodstop kan altijd worden uitgevoerd zolang de applicatie draait. | Succesrate = 100% | X
Na de noodstop verwerkt de applicatie geen nieuwe opdrachten meer. | | X
De robotarm beweegt tijdens het initialiseren met halve snelhied. | Max speed = 50% | X
De range of motion is aan te passen in graden voor elke DoF. | | X

### Reliability

Beschrijving | Required QoS | Behaald
-|-|-
De robotarm kan worden aangestuurd met een maximale afwijking van 1 graden. | Afwijking < 1 graden | X
De arm beweegt na het opstarten altijd standaard naar de park positie. | | X

### Security

Beschrijving | Required QoS | Behaald
-|-|-
De applicatie beschermt de robotarm tegen foutieve input. | | X

### Quality

Beschrijving | Required QoS | Behaald
-|-|-
De applicatie geeft aan wanneer een bepaalde beweging niet binnen de tijd gehaald kan worden. | | 
De applicatie geeft aan wanneer een gegeven hoek niet uitgevoerd kan worden ivm limitieten van de servo's. | |
De applicatie geeft feedback wanneer input syntactisch niet correct is. | | X
Tijdens het bewegen kan de arm onderbroken worden met een nieuwe opdracht. | | X
De afwijking van de servo motoren is aanpasbaar. | | X
Er kunnen opdrachten worden toegevoegd aan een wachtrij. | |
Snelheid is instelbaar voor elke DoF in procent van maximale snelheid. | | X
De tijd van een beweging is instelbaar. | | X

## Messages

### EmergencyStop & EndProgram
EmengencyStop en EndProgram zijn lege messages, een `std_msgs::Empty` uit de ROS bibliotheek. Hiervoor is gekozen omdat deze berichten geen inhoud nodig hebben. De berichten zelf werken als een trigger voor de Driver.

### Config_arm
Om de configuratie te kunnen instellen wordt dit bericht gebruikt. Het bericht bestaat uit een request en response wat het een service maakt. Voor het gebruik in code van het config_arm bericht moet er `Driver::` voor `config_arm` staan, omdat config_arm bij de Driver package hoort. De request bestaat uit twee arrays. De eerste is een order, hierin staat de volgorde van assen in de andere arrays. De assen zijn gekenmerkt met behulp van een enum. De tweede is een array met de configuratie offsets in graden, deze offsets zijn getallen tussen de -15 en 15. Als response wordt er een boolean array gegeven met daarin `True` voor alle assen die zijn gelukt.

### Control_arm
Voor een nieuwe beweging wordt er gebruik gemaakt van het control_arm bericht. Control_arm bevindt zich in de Driver package wat maakt dat er `Driver::` gebruikt moet worden in code voor gebruik van control_arm. Het bericht is een service wat betekend dat deze bestaat uit twee onderdelen, een request en response. De request bevat een order array, hierin staat volgorde van assen gekenmerkt met een enum. De order wordt gebruikt voor de andere array in het bericht. Array angles bevat de nieuwe positie van de as in graden. Array speeds bevat de snelheid waarin de nieuwe positie gemaakt moet worden in uS. Time geeft de tijd aan waarin de volledige beweging gemaakt moet worden in mS. De response bevat een boolean array met daarin `True` voor alle assen waarvoor de beweging mogelijk is.

# Gebruik

In dit hoofdstuk kunt u lezen hoe u de interface kunt gebruiken om de robotarm aan te sturen.

## Opzet

Dit hoofdstuk ligt toe hoe u de applicatie opzet voordat u deze kan gebruiken.
1. Navigeer naar een catkin_workspace.
2. Voer `git clone git@github.com:bartgijsbertsenHAN/WoR-World-BP-interface.git` uit in een terminal.
3. Voer `catkin_make` uit in een terminal.
4. Voer `source devel/setup.bash` uit in een terminal.

## Opstarten

Voor de volgende stappen uit om de applicatie op te starten.
1. Ga naar de root van de catkin_workspace.
2. Start een roscore met het commando `roscore`.
3. Voer `rosrun driver control_node` uit.
4. Open een nieuwe terminal en voer `rosrun driver driver_node <PORT>` met PORT de USB poort waar de robotarm aan verbonden is. Deze poort is te vinden door `ls /dev/tty*` uit te voeren in een terminal.