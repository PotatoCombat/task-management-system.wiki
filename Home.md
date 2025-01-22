Welcome to the task-management-system wiki!


DROP DATABASE IF EXISTS tms;

CREATE DATABASE tms
DEFAULT CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;

USE tms;

CREATE TABLE IF NOT EXISTS users (
	user_username VARCHAR(50) NOT NULL,
    user_password VARCHAR(255) NOT NULL,
    user_email VARCHAR(100),
    user_enabled BOOLEAN NOT NULL DEFAULT TRUE,
    PRIMARY KEY (user_username)
) ENGINE=InnoDB;

INSERT INTO users (user_username, user_password, user_email)
VALUES ('admin', '', '@gmail.com');

CREATE TABLE IF NOT EXISTS  user_group (
	user_group_username VARCHAR(50) NOT NULL DEFAULT '-',
    user_group_groupName VARCHAR(50) NOT NULL,
    PRIMARY KEY (user_group_username, user_group_groupname)
) ENGINE=InnoDB;

INSERT INTO user_group (user_group_groupName)
VALUES ('ADMIN'), ('PL'), ('PM');

INSERT INTO user_group (user_group_username, user_group_groupName)
VALUES ('admin', 'ADMIN');

DELIMITER $$

CREATE PROCEDURE create_user (
	IN p_username VARCHAR(50),
	IN p_password VARCHAR(255),
	IN p_email VARCHAR(100)
)
BEGIN
	INSERT INTO users (user_username, user_password, user_email)
    VALUES (p_username, p_password, p_email);
END $$

DELIMITER ;

CALL create_user('potato', 'potato', 'potato@potato.potato');