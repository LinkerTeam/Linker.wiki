```
CREATE SCHEMA IF NOT EXISTS `linker` DEFAULT CHARACTER SET utf8 ;
USE `linker` ;

-- -----------------------------------------------------
-- Table `linker`.`PCL_STATUS`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`PCL_STATUS` (
  `ID` INT(11) NOT NULL AUTO_INCREMENT,
  `CODE` CHAR(5) NOT NULL,
  PRIMARY KEY (`ID`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
COMMENT = '1: 진행\n2: 달성(완료)\n3: 가리기(숨기기)';


-- -----------------------------------------------------
-- Table `linker`.`TEAM`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`TEAM` (
  `ID` INT(11) NOT NULL,
  `NAME` VARCHAR(20) NOT NULL COMMENT '팀 이름',
  `CDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP COMMENT '팀 생성날짜',
  PRIMARY KEY (`ID`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
COMMENT = '팀 테이블';


-- -----------------------------------------------------
-- Table `linker`.`USER`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`USER` (
  `ID` INT(11) NOT NULL AUTO_INCREMENT COMMENT '회원 아이디',
  `EMAIL` VARCHAR(30) NOT NULL COMMENT '회원 이메일',
  `PASSWORD` CHAR(20) NOT NULL COMMENT '회원 비밀번호',
  `NICKNAME` CHAR(15) NOT NULL COMMENT '회원 닉네임',
  `CDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP COMMENT '회원 가입 날짜',
  `PROFILE` VARCHAR(100) NULL DEFAULT NULL COMMENT '회원 사진 프로필 경로',
  `UDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '회원정보 수정 날짜',
  `GOOGLE` VARCHAR(45) NULL DEFAULT NULL COMMENT '회원 소셜 로그인',
  `DDATE` TIMESTAMP NULL DEFAULT NULL,
  `STATUS` TINYINT(4) NOT NULL DEFAULT '0' COMMENT '0번 : 인증 대기\n1번 : 인증완료\n2번 : 탈퇴 ',
  PRIMARY KEY (`ID`),
  UNIQUE INDEX `U_EMAIL_UNIQUE` (`EMAIL` ASC),
  UNIQUE INDEX `U_NICKNAME_UNIQUE` (`NICKNAME` ASC))
ENGINE = InnoDB
AUTO_INCREMENT = 4
DEFAULT CHARACTER SET = utf8
COMMENT = '회원 테이블';


-- -----------------------------------------------------
-- Table `linker`.`PROJECT`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`PROJECT` (
  `ID` INT(11) NOT NULL AUTO_INCREMENT COMMENT '프로젝트 아이디',
  `TITLE` VARCHAR(20) NOT NULL COMMENT '프로젝트 제목',
  `U_ID` INT(11) NOT NULL COMMENT '프로젝트를 생성한 사람(생성자)',
  `CDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  `T_ID` INT(11) NOT NULL COMMENT '소속된 팀',
  `PS_ID` INT(11) NOT NULL COMMENT '상태코드',
  PRIMARY KEY (`ID`),
  INDEX `fk_PROJECT_USER1_idx` (`U_ID` ASC),
  INDEX `fk_PROJECT_TEAM1_idx` (`T_ID` ASC),
  INDEX `fk_PROJECT_PCL_STATUS1_idx` (`PS_ID` ASC),
  CONSTRAINT `fk_PROJECT_PCL_STATUS1`
    FOREIGN KEY (`PS_ID`)
    REFERENCES `linker`.`PCL_STATUS` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_PROJECT_TEAM1`
    FOREIGN KEY (`T_ID`)
    REFERENCES `linker`.`TEAM` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_PROJECT_USER1`
    FOREIGN KEY (`U_ID`)
    REFERENCES `linker`.`USER` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `linker`.`CARDLIST`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`CARDLIST` (
  `ID` INT(11) NOT NULL AUTO_INCREMENT COMMENT '카드 리스트 아이디',
  `P_ID` INT(11) NOT NULL COMMENT '소속된 프로젝트',
  `U_ID` INT(11) NOT NULL COMMENT '카드리스트 생성한 사람\n',
  `TITLE` VARCHAR(20) NOT NULL COMMENT '카드리스트 제목',
  `CDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP COMMENT '카드 생성 시간',
  `UDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '카드 리스트 업데이트 시간',
  `PS_ID` INT(11) NOT NULL,
  PRIMARY KEY (`ID`),
  INDEX `fk_CARDLIST_PROJECT1_idx` (`P_ID` ASC),
  INDEX `fk_CARDLIST_USER1_idx` (`U_ID` ASC),
  INDEX `fk_CARDLIST_PCL_STATUS1_idx` (`PS_ID` ASC),
  CONSTRAINT `fk_CARDLIST_PCL_STATUS1`
    FOREIGN KEY (`PS_ID`)
    REFERENCES `linker`.`PCL_STATUS` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_CARDLIST_PROJECT1`
    FOREIGN KEY (`P_ID`)
    REFERENCES `linker`.`PROJECT` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_CARDLIST_USER1`
    FOREIGN KEY (`U_ID`)
    REFERENCES `linker`.`USER` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
COMMENT = '카드 리스트';


-- -----------------------------------------------------
-- Table `linker`.`CARD`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`CARD` (
  `ID` INT(11) NOT NULL AUTO_INCREMENT COMMENT '카드 아이디',
  `U_ID` INT(11) NOT NULL COMMENT '카드 생성한 사람',
  `TITLE` VARCHAR(20) NOT NULL COMMENT '카드 제목',
  `CONTENT` TEXT NULL DEFAULT NULL COMMENT '카드 내용',
  `CDATE` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '카드 생성 시간\n',
  `UDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '카드 수정 시간\n',
  `DDATE` TIMESTAMP NULL DEFAULT NULL COMMENT '카드 가리기 시간',
  `CL_ID` INT(11) NOT NULL COMMENT '카드가 속한 카드리스트',
  `PS_ID` INT(11) NOT NULL,
  PRIMARY KEY (`ID`),
  INDEX `fk_CARD_USER1_idx` (`U_ID` ASC),
  INDEX `fk_CARD_CARDLIST1_idx` (`CL_ID` ASC),
  INDEX `fk_CARD_PCL_STATUS1_idx` (`PS_ID` ASC),
  CONSTRAINT `fk_CARD_CARDLIST1`
    FOREIGN KEY (`CL_ID`)
    REFERENCES `linker`.`CARDLIST` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_CARD_PCL_STATUS1`
    FOREIGN KEY (`PS_ID`)
    REFERENCES `linker`.`PCL_STATUS` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_CARD_USER1`
    FOREIGN KEY (`U_ID`)
    REFERENCES `linker`.`USER` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `linker`.`C_FILE`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`C_FILE` (
  `ID` INT(11) NOT NULL AUTO_INCREMENT,
  `FILE` VARCHAR(100) NOT NULL COMMENT '파일경로\n',
  `MIME` CHAR(8) NOT NULL COMMENT '파일타입\n',
  `C_ID` INT(11) NOT NULL,
  PRIMARY KEY (`ID`),
  INDEX `fk_C_FILE_CARD1_idx` (`C_ID` ASC),
  CONSTRAINT `fk_C_FILE_CARD1`
    FOREIGN KEY (`C_ID`)
    REFERENCES `linker`.`CARD` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `linker`.`C_MANAGER`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`C_MANAGER` (
  `C_ID` INT(11) NOT NULL,
  `U_ID` INT(11) NOT NULL,
  `CDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`C_ID`, `U_ID`),
  INDEX `fk_C_MANAGER_CARD1_idx` (`C_ID` ASC),
  INDEX `fk_C_MANAGER_USER1_idx` (`U_ID` ASC),
  CONSTRAINT `fk_C_MANAGER_CARD1`
    FOREIGN KEY (`C_ID`)
    REFERENCES `linker`.`CARD` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_C_MANAGER_USER1`
    FOREIGN KEY (`U_ID`)
    REFERENCES `linker`.`USER` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `linker`.`HISTORY`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`HISTORY` (
  `ID` INT(11) NOT NULL AUTO_INCREMENT,
  `CDATE` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  `CONTENT` VARCHAR(500) NOT NULL COMMENT '이력 내역',
  `CODE` TINYINT(4) NULL DEFAULT NULL COMMENT '0:  TEAM_HAS_USER\n1: PROJECT\n2: CARDLIST\n3: CARD\n4: C_FILE\n',
  `U_ID` INT(11) NOT NULL,
  PRIMARY KEY (`ID`),
  INDEX `fk_HISTORY_USER1_idx` (`U_ID` ASC),
  CONSTRAINT `fk_HISTORY_USER1`
    FOREIGN KEY (`U_ID`)
    REFERENCES `linker`.`USER` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `linker`.`TEAM_HAS_USER`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `linker`.`TEAM_HAS_USER` (
  `T_ID` INT(11) NOT NULL COMMENT '팀 아이디',
  `U_ID` INT(11) NOT NULL COMMENT '회원 아이디',
  `AUTH` TINYINT(4) NOT NULL COMMENT '0 번 : 소유자(팀을 생성한사람)\n1 번 : 관리자(소유자와 같은 권한을 가진 사람 단, 팀을 삭제할수 있는 권한은 없음, 회원 추방기능가능)\n2 번 : 팀원(카드에 관한 권한만 부여, 프로젝트 생성을 못함)',
  PRIMARY KEY (`T_ID`, `U_ID`),
  INDEX `fk_TEAM_has_USER_USER1_idx` (`U_ID` ASC),
  INDEX `fk_TEAM_has_USER_TEAM_idx` (`T_ID` ASC),
  CONSTRAINT `fk_TEAM_has_USER_TEAM`
    FOREIGN KEY (`T_ID`)
    REFERENCES `linker`.`TEAM` (`ID`)
    ON DELETE CASCADE
    ON UPDATE CASCADE,
  CONSTRAINT `fk_TEAM_has_USER_USER1`
    FOREIGN KEY (`U_ID`)
    REFERENCES `linker`.`USER` (`ID`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;
```