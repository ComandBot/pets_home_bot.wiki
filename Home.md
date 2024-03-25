# План разработки проекта

## 1. Примерная логика работы бота

![PetsBot.jpg](images%2FPetsBot.jpg)

## 2. Схема базы данных и ее описание

![shelter.png](images%2Fshelter.png)


### 2.1 Описание сущностей

#### 2.1.1 Shelter - описывает приют для животных.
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

#### 2.1.2 ShelterInfo - описывает дополнительную информацию о приюте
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

#### 2.1.3 Consultation - описывает консультации приюта, которые может получить пользователь.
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

#### 2.1.4 Pet - описывает животное.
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

#### 2.1.5 PetUser - описывает усыновителя.
Имеет следующие поля:
* **private int id** - идентификатор усыновителя
* **private int chatIde** - id чата усыновителя по которому мы будем связываться
* **private List<Owner> owners** - один усыновитель может быть владельцем нескольких животных, т.е. это список 
владельцев
* **private Volunteer volunteer** - волонтер с которым работает усыновитель
* **private List<Contact> contacts** - список контактов усыновителя

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.*;

import java.util.List;


@Entity
@Data
@Table(name = "pets_user")
public class PetUser {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "chat_id")
    private int chatId;

    @OneToMany(mappedBy = "ownerId.petUser", fetch = FetchType.LAZY,
            cascade = CascadeType.ALL)
    private List<Owner> owners;

    @OneToOne(mappedBy = "workUserId")
    private Volunteer volunteer;

    @OneToMany(mappedBy = "petUser")
    private List<Contact> contacts;
}
```

#### 2.1.6 Contact - описывает контактные данные усыновителя.
Имеет следующие поля:
* **private int id** - идентификатор контакта
* **private String phoneNumber** - номер телефона усыновителя
* **private PetUser petUser** - усыновитель, которому принадлежит контакт

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
@Table(name = "contacts")
public class Contact {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "phone_number")
    private String phoneNumber;

    @ManyToOne
    @JoinColumn(name = "pet_user_id")
    private PetUser petUser;
}
```

#### 2.1.7 Owner - описывает владельцев животных.
Имеет следующие поля:
* **OwnerId ownerId** - составной ключ владельца
* **private int testPeriod** - испытательный срок
* **private LocalDateTime dateDelivery** - дата усыновления(от нее будет отсчитываться испытательный срок)
* **private List<Report> reports** - список отчетов от владельцев

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;
import org.hibernate.annotations.CreationTimestamp;

import java.time.LocalDateTime;
import java.util.List;

@Entity
@Data
@Table(name = "owners")
public class Owner {

    @EmbeddedId
    OwnerId ownerId;

    @Column(name = "test_period")
    private int testPeriod;

    @Column(name = "date_delivery")
    @CreationTimestamp
    private LocalDateTime dateDelivery;

    @OneToMany(mappedBy = "owner")
    private List<Report> reports;
}
```

#### 2.1.8 OwnerId - класс, описывающий составной ключ для владельца Owner.
Имеет следующие поля:
* **private PetUser petUser** - идентификатор усыновителя
* **private Pet pet** - идентификатор усыновленного животного

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;

import java.io.Serializable;

@Data
@Embeddable
public class OwnerId implements Serializable {
    @ManyToOne
    @JoinColumn(name = "pet_user_id")
    private PetUser petUser;

    @OneToOne
    @JoinColumn(name = "pet_id")
    private Pet pet;
}
```

#### 2.1.9 AvatarPet - сущность описывающая конкретное животное.
Имеет следующие поля:
* **private int id** - идентификатор аватара
* **private String description** - подробное описание животного
* **private byte[] data** - фото животного
* **private Pet pet** - животное, которому принадлежит аватар

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
@Table(name = "pets_avatars")
public class AvatarPet {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(columnDefinition = "TEXT")
    private String description;

    @Lob
    private byte[] data;

    @OneToOne
    @JoinColumn(name = "pet_id")
    private Pet pet;
}
```

#### 2.1.10 Report - сущность описывающая отчет отправляемый владельцем.
Имеет следующие поля:
* **private int id** - идентификатор отчета
* **private byte[] photo** - фото животного
* **private String diet** - описание питания животного
* **private String condition** - общее самочувствие и привыкание к новому месту
* **private String behaviour** - изменения в поведении: отказ от старых привычек, приобретение новых
* **private boolean isViewed** - отметка о просмотре отчета
* **private LocalDateTime dateReport** - дата отправки отчета(опираясь на нее мы определим задержал
пользователь отчет или нет)
* **private Owner owner** - владелец, которому принадлежит отчет

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;
import org.hibernate.annotations.CreationTimestamp;

import java.time.LocalDateTime;

@Entity
@Data
@Table(name = "reports")
public class Report {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Lob
    private byte[] photo;

    @Column(columnDefinition = "TEXT")
    private String diet;

    @Column(columnDefinition = "TEXT")
    private String condition;

    @Column(columnDefinition = "TEXT")
    private String behaviour;

    @Column(name = "is_viewed")
    private boolean isViewed;

    @Column(name = "date_report")
    @CreationTimestamp
    private LocalDateTime dateReport;

    @ManyToOne
    @JoinColumns({
            @JoinColumn(
                    name = "pet_user_id",
                    referencedColumnName = "pet_user_id"),
            @JoinColumn(
                    name = "pet_id",
                    referencedColumnName = "pet_id")
    })
    private Owner owner;
}
```

#### 2.1.11 Volunteer - сущность описывающая волонтеров.
Имеет следующие поля:
* **private int id** - идентификатор волонтера
* **private int chatId** - id чата волонтера с которым будет связываться усыновитель
* **private PetUser workUserIdt** - усыновитель, с которым работает волонтер

```java
package ru.skypro.pets_home_bot.api_bot.model;

import jakarta.persistence.*;
import lombok.Data;

@Entity
@Data
@Table(name = "volunteers")
public class Volunteer {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    @Column(name = "chat_id")
    private int chatId;

    @OneToOne
    @JoinColumn(name = "work_user_id")
    private PetUser workUserId;
}
```







