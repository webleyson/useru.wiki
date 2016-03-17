-- phpMyAdmin SQL Dump
-- version 3.5.2.2
-- http://www.phpmyadmin.net
--
-- Host: 127.0.0.1
-- Generation Time: Mar 17, 2016 at 08:45 PM
-- Server version: 5.5.27
-- PHP Version: 5.4.7

SET SQL_MODE="NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8 */;

--
-- Database: `useru`
--

-- --------------------------------------------------------

--
-- Table structure for table `categories`
--

CREATE TABLE IF NOT EXISTS `categories` (
  `cat_id` int(3) unsigned NOT NULL AUTO_INCREMENT,
  `parent_id` int(10) unsigned NOT NULL DEFAULT '0',
  `category_title` varchar(64) NOT NULL,
  PRIMARY KEY (`cat_id`),
  KEY `cat_id` (`cat_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=21 ;

--
-- Dumping data for table `categories`
--

INSERT INTO `categories` (`cat_id`, `parent_id`, `category_title`) VALUES
(1, 0, 'Sport'),
(2, 0, 'Music'),
(3, 0, 'Technology'),
(4, 0, 'Science'),
(5, 0, 'Art'),
(6, 0, 'Children'),
(7, 0, 'Health'),
(8, 0, 'Food'),
(9, 0, 'Business'),
(10, 0, 'Media'),
(11, 1, 'Rugby'),
(12, 1, 'Football'),
(13, 1, 'Tennis'),
(14, 1, 'Golf'),
(15, 1, 'Snooker'),
(16, 1, 'Cricket'),
(17, 1, 'American Football'),
(18, 1, 'Baseball'),
(19, 1, 'Mountain Biking'),
(20, 1, 'Cycling');

-- --------------------------------------------------------

--
-- Table structure for table `pending`
--

CREATE TABLE IF NOT EXISTS `pending` (
  `user_id` int(11) NOT NULL,
  `token` char(10) NOT NULL,
  `created_date` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

-- --------------------------------------------------------

--
-- Table structure for table `posts`
--

CREATE TABLE IF NOT EXISTS `posts` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `category_id` int(3) unsigned NOT NULL,
  `subcategory_id` int(3) unsigned NOT NULL,
  `text` varchar(500) NOT NULL,
  `image` text NOT NULL,
  `title` varchar(50) NOT NULL,
  `canonicalUrl` varchar(300) NOT NULL,
  `url` varchar(500) NOT NULL,
  `description` text NOT NULL,
  `iframe` text NOT NULL,
  `post` longtext NOT NULL,
  `user_id` int(11) NOT NULL,
  `genius` tinyint(1) NOT NULL,
  `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `category_id` (`category_id`),
  KEY `subcategory_id` (`subcategory_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=42 ;

--
-- Dumping data for table `posts`
--

INSERT INTO `posts` (`id`, `category_id`, `subcategory_id`, `text`, `image`, `title`, `canonicalUrl`, `url`, `description`, `iframe`, `post`, `user_id`, `genius`, `created`) VALUES
(39, 0, 0, '', 'http://i2.ytimg.com/vi/muSLO0v0QYQ/hqdefault.jpg', '', 'www.youtube.com', 'https://www.youtube.com/watch?v=muSLO0v0QYQ', 'Enter a description', '<iframe id="20160214205241muSLO0v0QYQ" style="display: none; margin-bottom: 5px;" width="499" height="368" src="http://www.youtube.com/embed/muSLO0v0QYQ" frameborder="0" allowfullscreen></iframe>', 'https://www.youtube.com/watch?v=muSLO0v0QYQ\n\nThis is a real bad boy', 2, 0, '2016-02-14 19:52:44'),
(40, 0, 0, '', 'http://i2.ytimg.com/vi/muSLO0v0QYQ/hqdefault.jpg', 'This is the newest title', 'www.youtube.com', 'https://www.youtube.com/watch?v=muSLO0v0QYQ', 'jans;jdnajksn dkjansdkjnaksjndkjans dkjan sjdn ajknsd kja nsdkjan sk jdnakj sdnkjansdkjnaksdn', '<iframe id="20160214210208muSLO0v0QYQ" style="display: none; margin-bottom: 5px;" width="499" height="368" src="http://www.youtube.com/embed/muSLO0v0QYQ" frameborder="0" allowfullscreen></iframe>', 'https://www.youtube.com/watch?v=muSLO0v0QYQ', 2, 0, '2016-02-14 20:03:30'),
(41, 0, 0, '', 'http://i2.ytimg.com/vi/A6bZTi8MVyM/hqdefault.jpg', '', 'www.youtube.com', 'https://www.youtube.com/watch?v=A6bZTi8MVyM', 'bakbsjbasjdbakjsbd  ojubu', '<iframe id="20160303220652A6bZTi8MVyM" style="display: none; margin-bottom: 5px;" width="499" height="368" src="http://www.youtube.com/embed/A6bZTi8MVyM" frameborder="0" allowfullscreen></iframe>', 'https://www.youtube.com/watch?v=A6bZTi8MVyM', 2, 0, '2016-03-03 21:07:12');

-- --------------------------------------------------------

--
-- Table structure for table `posts_likes`
--

CREATE TABLE IF NOT EXISTS `posts_likes` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `user` int(11) NOT NULL,
  `post` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=6 ;

--
-- Dumping data for table `posts_likes`
--

INSERT INTO `posts_likes` (`id`, `user`, `post`) VALUES
(1, 1, 1),
(2, 1, 2),
(3, 1, 4),
(4, 2, 1),
(5, 2, 11);

-- --------------------------------------------------------

--
-- Table structure for table `replies`
--

CREATE TABLE IF NOT EXISTS `replies` (
  `reply_id` int(3) unsigned NOT NULL AUTO_INCREMENT,
  `category_id` int(3) unsigned NOT NULL,
  `subcategory_id` int(3) unsigned NOT NULL,
  `author` varchar(16) NOT NULL,
  `comment` text NOT NULL,
  `date_posted` date NOT NULL,
  PRIMARY KEY (`reply_id`),
  KEY `category_id` (`category_id`,`subcategory_id`),
  KEY `subcategory_id` (`subcategory_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 AUTO_INCREMENT=1 ;

-- --------------------------------------------------------

--
-- Table structure for table `subcategories`
--

CREATE TABLE IF NOT EXISTS `subcategories` (
  `subcat_id` int(3) unsigned NOT NULL AUTO_INCREMENT,
  `parent_id` int(3) unsigned NOT NULL,
  `subcategory_title` varchar(120) NOT NULL,
  `subcategory_desc` varchar(255) NOT NULL,
  PRIMARY KEY (`subcat_id`),
  UNIQUE KEY `parent_id` (`parent_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=11 ;

--
-- Dumping data for table `subcategories`
--

INSERT INTO `subcategories` (`subcat_id`, `parent_id`, `subcategory_title`, `subcategory_desc`) VALUES
(1, 1, 'Rugby', ''),
(2, 2, 'Football', ''),
(3, 3, 'Tennis', ''),
(4, 4, 'Golf', ''),
(5, 5, 'Snooker', ''),
(6, 6, 'Cricket', ''),
(7, 7, 'American Football', ''),
(8, 8, 'Baseball', ''),
(9, 9, 'Mountain Biking', ''),
(10, 10, 'Cycling', '');

-- --------------------------------------------------------

--
-- Table structure for table `users`
--

CREATE TABLE IF NOT EXISTS `users` (
  `user_id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `username` varchar(32) DEFAULT NULL,
  `password` varchar(32) DEFAULT NULL,
  `first_name` varchar(50) NOT NULL,
  `last_name` varchar(50) NOT NULL,
  `email` varchar(1024) NOT NULL,
  `email_code` varchar(32) NOT NULL,
  `active` int(11) DEFAULT '0',
  `location` varchar(32) DEFAULT NULL,
  `score` int(6) NOT NULL,
  `password_recover` int(11) NOT NULL DEFAULT '0',
  `type` int(1) NOT NULL DEFAULT '0',
  `allow_email` int(11) NOT NULL DEFAULT '1',
  `profile` varchar(55) NOT NULL,
  PRIMARY KEY (`user_id`),
  UNIQUE KEY `id` (`user_id`),
  KEY `id_2` (`user_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=latin1 AUTO_INCREMENT=3 ;

--
-- Dumping data for table `users`
--

INSERT INTO `users` (`user_id`, `username`, `password`, `first_name`, `last_name`, `email`, `email_code`, `active`, `location`, `score`, `password_recover`, `type`, `allow_email`, `profile`) VALUES
(1, 'webleyson', '99b0e8da24e29e4ccb5d7d76e677c2ac', 'Matt', 'Webley', 'webleydevelopment@gmail.com', 'ffea0a0a01f209b09ca3f23d6f092a2a', 1, 'Wales', 0, 0, 1, 1, 'images/profile/1_profie_pic.jpg'),
(2, 'ali', '5f4dcc3b5aa765d61d8327deb882cf99', 'Alison Mary', 'Mayers', 'alisonmayers@yahoo.com', '', 1, 'Wales', 0, 0, 2, 1, 'images/profile/2_profie_pic.jpg');

--
-- Constraints for dumped tables
--

--
-- Constraints for table `replies`
--
ALTER TABLE `replies`
  ADD CONSTRAINT `replies_ibfk_1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`cat_id`),
  ADD CONSTRAINT `replies_ibfk_2` FOREIGN KEY (`subcategory_id`) REFERENCES `subcategories` (`subcat_id`);

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
