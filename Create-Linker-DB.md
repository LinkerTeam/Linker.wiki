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
create table if not exists `linker`.`pcl_status` (
  `id` int(11) not null auto_increment,
  `code` char(5) not null,
  primary key (`id`))
engine = innodb
auto_increment = 4
default character set = utf8
comment = '1: 진행\n2: 달성(완료)\n3: 가리기(숨기기)';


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
create table if not exists `linker`.`user` (
  `id` int(11) not null auto_increment comment '회원 아이디',
  `email` varchar(30) not null comment '회원 이메일',
  `password` char(20) not null comment '회원 비밀번호',
  `nickname` char(15) not null comment '회원 닉네임',
  `cdate` timestamp null default current_timestamp comment '회원 가입 날짜',
  `profile` varchar(100) null default null comment '회원 사진 프로필 경로',
  `udate` timestamp null default current_timestamp on update current_timestamp comment '회원정보 수정 날짜',
  `google` varchar(45) null default null comment '회원 소셜 로그인',
  `ddate` timestamp null default null,
  `status` tinyint(4) not null default '0' comment '0번 : 인증 대기\n1번 : 인증완료\n2번 : 탈퇴 ',
  primary key (`id`),
  unique index `u_email_unique` (`email` asc),
  unique index `u_nickname_unique` (`nickname` asc))
engine = innodb
default character set = utf8
comment = '회원 테이블';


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
  `ps_id` int(11) not null,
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
  `ddate` timestamp null default null comment '카드 가리기 시간',
  `cl_id` int(11) not null comment '카드가 속한 카드리스트',
  `ps_id` int(11) not null,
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
-- table `linker`.`c_file`
-- -----------------------------------------------------
create table if not exists `linker`.`c_file` (
  `id` int(11) not null auto_increment,
  `file` varchar(100) not null comment '파일경로\n',
  `mime` char(8) not null comment '파일타입\n',
  `c_id` int(11) not null,
  primary key (`id`),
  index `fk_c_file_card1_idx` (`c_id` asc),
  constraint `fk_c_file_card1`
    foreign key (`c_id`)
    references `linker`.`card` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8;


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
  primary key (`id`),
  index `fk_history_user1_idx` (`u_id` asc),
  constraint `fk_history_user1`
    foreign key (`u_id`)
    references `linker`.`user` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8;


-- -----------------------------------------------------
-- table `linker`.`team_has_user`
-- -----------------------------------------------------
create table if not exists `linker`.`team_has_user` (
  `t_id` int(11) not null comment '팀 아이디',
  `auth` tinyint(4) not null comment '0 번 : 소유자(팀을 생성한사람)\n1 번 : 관리자(소유자와 같은 권한을 가진 사람 단, 팀을 삭제할수 있는 권한은 없음, 회원 추방기능가능)\n2 번 : 팀원(카드에 관한 권한만 부여, 프로젝트 생성을 못함)',
  `u_id` int(11) not null,
  index `fk_team_has_user_team_idx` (`t_id` asc),
  index `fk_team_has_user_user1_idx` (`u_id` asc),
  constraint `fk_team_has_user_user1`
    foreign key (`u_id`)
    references `linker`.`user` (`id`)
    on delete cascade
    on update cascade,
  constraint `fk_team_has_user_team`
    foreign key (`t_id`)
    references `linker`.`team` (`id`)
    on delete cascade
    on update cascade)
engine = innodb
default character set = utf8;


ALTER TABLE `linker`.`pcl_status` 
AUTO_INCREMENT = 1 ;


set sql_mode=@old_sql_mode;
set foreign_key_checks=@old_foreign_key_checks;
set unique_checks=@old_unique_checks;


ALTER TABLE `linker`.`cardlist` 
DROP FOREIGN KEY `fk_cardlist_pcl_status1`;
ALTER TABLE `linker`.`cardlist` 
CHANGE COLUMN `ps_id` `ps_id` INT(11) NOT NULL DEFAULT 1 ;
ALTER TABLE `linker`.`cardlist` 
ADD CONSTRAINT `fk_cardlist_pcl_status1`
  FOREIGN KEY (`ps_id`)
  REFERENCES `linker`.`pcl_status` (`id`)
  ON DELETE NO ACTION
  ON UPDATE NO ACTION;


ALTER TABLE `linker`.`history` 
ADD COLUMN `p_id` INT(11) NOT NULL AFTER `u_id`,
ADD INDEX `fk_history_project_idx` (`p_id` ASC);
ALTER TABLE `linker`.`history` 
ADD CONSTRAINT `fk_history_project`
  FOREIGN KEY (`p_id`)
  REFERENCES `linker`.`project` (`id`)
  ON DELETE NO ACTION
  ON UPDATE NO ACTION;
```