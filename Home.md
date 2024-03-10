# План разработки проекта

## 1. Схема базы данных ее описание

![shelter.png](images%2Fshelter.png)


### 1.1 Описание сущностей

#### 1.1.1 Shelter - описывает приют для животных.
Имеет следующие поля:
* **private int id** - идентификатор приюта
* **private String nameShelter** - наименование приюта
* **private String description** - описание приюта
* **private byte[] scheme** - схема подъезда
* **private PetsTypes petsTypes** - тип животных содержащихся в приюте
* **private List<Pet> pets** - список животных приюта
* **private List<Consultation> consultations** - список консультаций предоставляемых приютом
* **private List<ShelterInfo> shelterInfos** - дополнительная информация о приюте

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;
import ru.skypro.pets_home_bot.api_bot.enums.PetsTypes;
import java.util.List;

@Entity
@Data
@Table(name = "shelters")
public class Shelter {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "name_shelter")
    private String nameShelter;

    @Column(columnDefinition = "TEXT")
    private String description;

    @Lob
    private byte[] scheme;

    @Column(name = "pet_type")
    @Enumerated(EnumType.STRING)
    private PetsTypes petsTypes;

    @OneToMany(mappedBy = "shelter")
    private List<Pet> pets;

    @OneToMany(mappedBy = "shelter")
    private List<Consultation> consultations;

    @OneToMany(mappedBy = "shelter")
    private List<ShelterInfo> shelterInfos;
}
```

#### 1.1.2 ShelterInfo - описывает дополнительную информацию о приюте
Имеет следующие поля:
* **private int id** - идентификатор дополнительной информации
* **private String typeInfo** - наименование информации(адрес приюта, пропускной режим и т.д)
* **private String definition** - непосредственный текст информации(ул. Ленина 24, получить пропуск и т. д.)
* **private Shelter shelter** - приют к которой относится информация

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
@Table(name = "shelter_info")
public class ShelterInfo {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "type_info")
    private String typeInfo;

    @Column(columnDefinition = "TEXT")
    private String definition;

    @ManyToOne
    @JoinColumn(name = "shelter_id")
    private Shelter shelter;
}
```

#### 1.1.3 Consultation - описывает консультации приюта, которые может получить пользователь.
Имеет следующие поля:
* **private int id** - идентификатор консультации
* **private String typeInfo** - наименование консультации(информация о кинологах, транпортировка животных и т.д.)
* **private String definition** - непосредственный текст консультации(номер кинолога, транспортировать в клетке и т. д.)
* **private Shelter shelter** - приют к которой относится консультация

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
@Table(name = "consultations")
public class Consultation {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "type_consultation")
    private String typeConsultation;

    @Column(columnDefinition = "TEXT")
    private String definition;

    @ManyToOne
    @JoinColumn(name = "shelter_id")
    private Shelter shelter;
}
```

#### 1.1.4 Pet - описывает животное.
Имеет следующие поля:
* **private int id** - идентификатор животного
* **private String name** - имя животного
* **private Owner owner** - усыновитель животного
* **private AvatarPet avatarPet** - аватар животного с фото и подробным описанием
* **private Shelter shelter** - приют в котором находится или находилось животное

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
@Table(name = "pets")
public class Pet {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "pet_name")
    private String name;

    @OneToOne(mappedBy = "ownerId.pet")
    private Owner owner;

    @OneToOne(mappedBy = "pet")
    private AvatarPet avatarPet;

    @ManyToOne
    @JoinColumn(name = "shelter_id")
    private Shelter shelter;
}
```





