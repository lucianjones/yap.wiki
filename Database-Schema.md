![schema](https://user-images.githubusercontent.com/63375283/116959669-3e80b580-ac6c-11eb-9250-0e34dceeea61.png)


# Users

|Name             |Type          |Details  |
|-----------------|--------------|---------|
|id               |integer       |PK       |
|user_name        |varchar(50)   |         |
|email            |varchar(100)  |         |
|hashed_password  |varchar(50)   |         |
|pic_url          |varchar(150)  |NULL     |
|first_name       |varchar(50)   |NULL     |
|last_name        |varchar(50)   |NULL     |

# Servers

|Name         |Type         |Details  |
|-------------|-------------|---------|
|id           |integer      |PK       |
|user_id      |integer      |FK       |
|server_name  |varchar(50)  |         |
|public       |boolean      |         |

# Channels

|Name          |Type         |Details  |
|--------------|-------------|---------|
|id            |integer      |PK       |
|server_id     |integer      |FK       |
|user_id       |integer      |FK       |
|channel_name  |varchar(50)  |         |
|public        |boolean      |         |

# Messages

|Name        |Type           |Details  |
|------------|---------------|---------|
|id          |integer        |PK       |
|user_id     |integer        |FK       |
|server_id   |integer        |FK       |
|channel_id  |integer        |FK       |
|body        |varchar(1000)  |         |
|image_url   |varchar(100)   |NULL     |
|created_at  |timestamp      |         |
|updated_at  |timestamp      |         |

# Friends (Join table)

|Name       |Type     |Details  |
|-----------|---------|---------|
|id         |integer  |PK       |
|user_id_1  |integer  |FK       |
|user_id_2  |integer  |FK       |

# Private Messages

|Name        |Type           |Details  |
|------------|---------------|---------|
|id          |integer        |PK       |
|user_id     |integer        |FK       |
|body        |varchar(1000)  |         |
|image_url   |varchar(100)   |NULL     |
|created_at  |timestamp      |         |
|updated_at  |timestamp      |         |


# Recipient

|Name                |Type           |Details  |
|--------------------|---------------|---------|
|id                  |integer        |PK       |
|user_id             |integer        |FK       |
|private_message_id  |integer        |FK       |