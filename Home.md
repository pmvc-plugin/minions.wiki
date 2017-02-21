## Get cookie name
    private function _getCookieName($one)
    {   
        $reg = '/(set\-cookie\:)(\s)?([^\=]*)/i';
        preg_match($reg, $one, $matches);
        return \PMVC\get($matches,3);
    }  
