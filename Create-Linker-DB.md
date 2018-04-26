```
-- mysql workbench forward engineering

set @old_unique_checks=@@unique_checks, unique_checks=0;
set @old_foreign_key_checks=@@foreign_key_checks, foreign_key_checks=0;
set @old_sql_mode=@@sql_mode, sql_mode='traditional,allow_invalid_dates';

-- -----------------------------------------------------
-- schema mydb
-- -----------------------------------------------------
-- -----------------------------------------------------
-- schema linker
-- -----------------------------------------------------

-- -----------------------------------------------------
-- schema linker
-- -----------------------------------------------------
create schema if not exists `linker` default character set utf8 ;
use `linker` ;

-- -----------------------------------------------------
-- table `linker`.`pcl_status`
-- -----------------------------------------------------
CREATE TABLE `pcl_status` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `code` char(5) NOT NULL,
  PRIMARY KEY (`id`)) 
ENGINE=InnoDB AUTO_INCREMENT=5 
DEFAULT CHARSET=utf8 
COMMENT='1: 진행\n2: 달성(완료)\n3: 가리기(숨기기)';

-- -----------------------------------------------------
-- table `linker`.`team`
-- -----------------------------------------------------
create table if not exists `linker`.`team` (
  `id` int(11) not null auto_increment,
  `name` varchar(20) not null comment '팀 이름',
  `cdate` timestamp null default current_timestamp comment '팀 생성날짜',
  primary key (`id`))
engine = innodb
default character set = utf8
comment = '팀 테이블';


-- -----------------------------------------------------
-- table `linker`.`user`
-- -----------------------------------------------------
CREATE TABLE `user` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '회원 아이디',
  `email` varchar(30) NOT NULL COMMENT '회원 이메일',
  `password` char(100) DEFAULT NULL COMMENT '회원 비밀번호\n구글 로그인시 널값으로 넣어준다. 구글로그인시에는 password가 필요없음으로 not null 체크 뻄\n시큐리티 떄문에 char100으로 넣어줌',
  `nickname` char(15) NOT NULL COMMENT '회원 닉네임',
  `cdate` timestamp NULL DEFAULT CURRENT_TIMESTAMP COMMENT '회원 가입 날짜',
  `profile` varchar(300) NOT NULL DEFAULT '/default.gif' COMMENT '회원 사진 프로필 경로\n\n*성은\n프로필 사진업로드시 이름이 길면 오류나기떄문에 늘려줌 varchar(100) -> varchar(300)',
  `udate` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '회원정보 수정 날짜\nCURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP 사용으로 update시 시간이 들어감',
  `google` tinyint(1) DEFAULT '0' COMMENT '회원 소셜 로그인\n구글 회원 가입시 1로 체크함\n로컬가입시 0으로 체크함',
  `ddate` timestamp NULL DEFAULT NULL COMMENT '탈퇴한 시간',
  `status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '0번 : 인증 대기\n1번 : 인증완료\n2번 : 탈퇴 ',
  `sessionkey` varchar(50) NOT NULL DEFAULT 'none' COMMENT '자동 로그인시 이키를 가지고 cookie에서 세션값과 비교',
  `sessionlimit` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00' COMMENT '세션 종료 시간을 정해둔다 7일간 세션을 저장',
  `authCode` varchar(60) DEFAULT NULL COMMENT '메일 인증 코드 ',
  PRIMARY KEY (`id`),
  UNIQUE KEY `u_email_unique` (`email`),
  UNIQUE KEY `u_nickname_unique` (`nickname`)
) ENGINE=InnoDB AUTO_INCREMENT=268 DEFAULT CHARSET=utf8 COMMENT='회원 테이블'


-- -----------------------------------------------------
-- table `linker`.`project`
-- -----------------------------------------------------
create table if not exists `linker`.`project` (
  `id` int(11) not null auto_increment comment '프로젝트 아이디',
  `title` varchar(20) not null comment '프로젝트 제목',
  `u_id` int(11) not null comment '프로젝트를 생성한 사람(생성자)',
  `cdate` timestamp null default current_timestamp,
  `t_id` int(11) not null comment '소속된 팀',
  `ps_id` int(11) not null comment '상태코드',
  primary key (`id`),
  index `fk_project_user1_idx` (`u_id` asc),
  index `fk_project_team1_idx` (`t_id` asc),
  index `fk_project_pcl_status1_idx` (`ps_id` asc),
  constraint `fk_project_pcl_status1`
    foreign key (`ps_id`)
    references `linker`.`pcl_status` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_project_team1`
    foreign key (`t_id`)
    references `linker`.`team` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_project_user1`
    foreign key (`u_id`)
    references `linker`.`user` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8;


-- -----------------------------------------------------
-- table `linker`.`cardlist`
-- -----------------------------------------------------
create table if not exists `linker`.`cardlist` (
  `id` int(11) not null auto_increment comment '카드 리스트 아이디',
  `p_id` int(11) not null comment '소속된 프로젝트',
  `u_id` int(11) not null comment '카드리스트 생성한 사람\n',
  `title` varchar(20) not null comment '카드리스트 제목',
  `cdate` timestamp null default current_timestamp comment '카드 생성 시간',
  `udate` timestamp null default current_timestamp on update current_timestamp comment '카드 리스트 업데이트 시간',
  `ps_id` int(11) not null default '1',
  primary key (`id`),
  index `fk_cardlist_project1_idx` (`p_id` asc),
  index `fk_cardlist_user1_idx` (`u_id` asc),
  index `fk_cardlist_pcl_status1_idx` (`ps_id` asc),
  constraint `fk_cardlist_pcl_status1`
    foreign key (`ps_id`)
    references `linker`.`pcl_status` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_cardlist_project1`
    foreign key (`p_id`)
    references `linker`.`project` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_cardlist_user1`
    foreign key (`u_id`)
    references `linker`.`user` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8
comment = '카드 리스트';


-- -----------------------------------------------------
-- table `linker`.`card`
-- -----------------------------------------------------
create table if not exists `linker`.`card` (
  `id` int(11) not null auto_increment comment '카드 아이디',
  `u_id` int(11) not null comment '카드 생성한 사람',
  `title` varchar(20) not null comment '카드 제목',
  `content` text null default null comment '카드 내용',
  `cdate` timestamp not null default current_timestamp comment '카드 생성 시간\n',
  `udate` timestamp null default current_timestamp on update current_timestamp comment '카드 수정 시간\n',
  `cl_id` int(11) not null comment '카드가 속한 카드리스트',
  `ps_id` int(11) not null default '1',
  primary key (`id`),
  index `fk_card_user1_idx` (`u_id` asc),
  index `fk_card_cardlist1_idx` (`cl_id` asc),
  index `fk_card_pcl_status1_idx` (`ps_id` asc),
  constraint `fk_card_cardlist1`
    foreign key (`cl_id`)
    references `linker`.`cardlist` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_card_pcl_status1`
    foreign key (`ps_id`)
    references `linker`.`pcl_status` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_card_user1`
    foreign key (`u_id`)
    references `linker`.`user` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8;


-- -----------------------------------------------------
-- table `linker`.`c_reply`
-- -----------------------------------------------------
CREATE TABLE `c_reply` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '댓글 아이디',
  `u_id` int(11) NOT NULL COMMENT '작성자',
  `c_id` int(11) NOT NULL COMMENT '소속된 카드',
  `content` text NOT NULL COMMENT '댓글 내용',
  `cdate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '작성일',
  `udate` timestamp NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '수정일',
  PRIMARY KEY (`id`),
  KEY `fk_c_reply_user1_idx` (`u_id`),
  KEY `fk_c_reply_card1_idx` (`c_id`),
  CONSTRAINT `fk_c_reply_card1` 
    FOREIGN KEY (`c_id`) 
    REFERENCES `card` (`id`) 
    ON DELETE NO ACTION 
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_c_reply_user1` 
    FOREIGN KEY (`u_id`) 
    REFERENCES `user` (`id`) 
    ON DELETE NO ACTION 
    ON UPDATE NO ACTION) 
ENGINE=InnoDB 
default character set = utf8;

-- -----------------------------------------------------
-- table `linker`.`c_file`
-- -----------------------------------------------------
CREATE TABLE `c_file` (
  `id` int(11) NOT NULL AUTO_INCREMENT COMMENT '첨부파일 고유id',
  `file` varchar(255) NOT NULL COMMENT '파일경로\n',
  `c_id` int(11) NOT NULL COMMENT '첨부파일이 업로드될 카드',
  `cdate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '업로드 날짜',
  `size` int(8) DEFAULT NULL COMMENT '파일 크기',
  PRIMARY KEY (`id`),
  KEY `fk_c_file_card1_idx` (`c_id`),
  CONSTRAINT `fk_c_file_card1` 
  FOREIGN KEY (`c_id`) 
  REFERENCES `card` (`id`) ON DELETE CASCADE ON UPDATE CASCADE) 
ENGINE=InnoDB AUTO_INCREMENT=88 
DEFAULT CHARSET=utf8;

-- -----------------------------------------------------
-- table `linker`.`c_manager`
-- -----------------------------------------------------
create table if not exists `linker`.`c_manager` (
  `c_id` int(11) not null,
  `u_id` int(11) not null,
  `cdate` timestamp null default current_timestamp,
  primary key (`c_id`, `u_id`),
  index `fk_c_manager_card1_idx` (`c_id` asc),
  index `fk_c_manager_user1_idx` (`u_id` asc),
  constraint `fk_c_manager_card1`
    foreign key (`c_id`)
    references `linker`.`card` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_c_manager_user1`
    foreign key (`u_id`)
    references `linker`.`user` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8;


-- -----------------------------------------------------
-- table `linker`.`history`
-- -----------------------------------------------------
create table if not exists `linker`.`history` (
  `id` int(11) not null auto_increment,
  `cdate` timestamp null default current_timestamp,
  `content` varchar(500) not null comment '이력 내역',
  `code` tinyint(4) null default null comment '0:  team_has_user\n1: project\n2: cardlist\n3: card\n4: c_file\n',
  `u_id` int(11) not null,
  `p_id` int(11) not null comment '해당 프로젝트 아이디',
  `c_id` int(11) null default null comment '해당 카드 아이디 (카드이력의 경우만)',
  primary key (`id`),
  index `fk_history_user1_idx` (`u_id` asc),
  constraint `fk_history_user1`
    foreign key (`u_id`)
    references `linker`.`user` (`id`)
    on delete cascade
    on update cascade,
  index `fk_history_project1_idx` (`p_id` asc),
  constraint `fk_history_project1`
    foreign key (`p_id`)
    references `linker`.`project` (`id`)
    on delete cascade
    on update cascade,
   index `fk_history_card1_idx` (`c_id` asc),
  constraint `fk_history_card1`
    foreign key (`c_id`)
    references `linker`.`card` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8;


-- -----------------------------------------------------
-- table `linker`.`team_has_user`
-- -----------------------------------------------------
CREATE TABLE `team_has_user` (
  `t_id` int(11) NOT NULL COMMENT '팀 아이디',
  `auth` tinyint(4) NOT NULL DEFAULT '2' COMMENT '0 번 : 소유자(팀을 생성한사람)\n1 번 : 관리자(소유자와 같은 권한을 가진 사람 단, 팀을 삭제할수 있는 권한은 없음, 회원 추방기능가능)\n2 번 : 팀원(카드에 관한 권한만 부여, 프로젝트 생성을 못함)',
  `u_id` int(11) NOT NULL,
  `status` tinyint(4) NOT NULL DEFAULT '0' COMMENT '멤버 초대 인증 상태\n\n0번 : 인증 대기\n1번 : 인증완료',
  KEY `fk_team_has_user_team_idx` (`t_id`),
  KEY `fk_team_has_user_user1_idx` (`u_id`),
  CONSTRAINT `fk_team_has_user_team` FOREIGN KEY (`t_id`) REFERENCES `team` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `fk_team_has_user_user1` FOREIGN KEY (`u_id`) REFERENCES `user` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8


ALTER TABLE `linker`.`pcl_status` 
AUTO_INCREMENT = 1 ;


set sql_mode=@old_sql_mode;
set foreign_key_checks=@old_foreign_key_checks;
set unique_checks=@old_unique_checks;


```