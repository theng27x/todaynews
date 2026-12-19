各位代码朋友们好，今天给大家分享一个苹果CMS视频采集模型的php完整代码，该源码能自动采集目标站所有的视频，欢迎大家测试使用。

代码如下：


<?php

/**
 * 采集模型 — 对接苹果CMS采集接口
 */
class Collect
{
    /**
     * 执行采集
     * 接口格式: {api_url}?ac=list&t={type_id}&pg={page}&h=24&r={mac}
     * 返回: {"code":1,"msg":"ok","page":1,"pagecount":10,"limit":20,"total":200,"list":[...]}
     */
    public static function run(array $source, App $app): array
    {
        $db = $app->db;
        $log = function (string $action, int $total, int $added, int $updated, string $msg) use ($db, $source) {
            $db->insert('collect_logs', [
                'source_id'  => (int)$source['id'],
                'site_id'    => (int)$source['site_id'],
                'action'     => $action,
                'total'      => $total,
                'added'      => $added,
                'updated'    => $updated,
                'message'    => mb_substr($msg, 0, 500),
                'created_at' => date('Y-m-d H:i:s'),
            ]);
        };

        $url = trim((string)$source['api_url']);
        if ($url === '') {
            $log('collect', 0, 0, 0, '接口地址为空');
            return ['ok' => false, 'message' => '接口地址为空'];
        }

        $typeId = (string)$source['type_id'];
        $mac    = (string)($source['mac'] ?: 'ce21b3ca4a1cd8c8b3f0b9e0e8b1c5a3');
        $hours  = (int)($source['collect_hours'] ?: 24);
        $limit  = (int)($source['limit_num'] ?: 0);

        // 构造请求 URL
        $sep = strpos($url, '?') === false ? '?' : '&';
        $reqUrl = $url . $sep . http_build_query([
            'ac' => 'list',
            't'  => $typeId,
            'pg' => 1,
            'h'  => $hours,
            'r'  => $mac,
        ]);

        $ctx = stream_context_create([
            'http' => [
                'timeout' => 20,
                'header'  => "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)\r\nAccept: application/json\r\n",
                'ignore_errors' => true,
            ],
            'ssl' => ['verify_peer' => false, 'verify_peer_name' => false],
        ]);

        $raw = @file_get_contents($reqUrl, false, $ctx);
        if ($raw === false) {
            $msg = '请求失败: ' . error_get_last()['message'] ?? '未知错误';
            $log('collect', 0, 0, 0, $msg);
            $db->update('collect_sources', ['last_at' => date('Y-m-d H:i:s'), 'last_status' => '失败'], 'id = :id', ['id' => (int)$source['id']]);
            return ['ok' => false, 'message' => $msg];
        }

        $json = json_decode($raw, true);
        if (!is_array($json) || empty($json['list'])) {
            $msg = '接口返回异常: ' . mb_substr((string)$raw, 0, 200);
            $log('collect', 0, 0, 0, $msg);
            $db->update('collect_sources', ['last_at' => date('Y-m-d H:i:s'), 'last_status' => '异常'], 'id = :id', ['id' => (int)$source['id']]);
            return ['ok' => false, 'message' => $msg];
        }

        $list = $json['list'];
        $added = 0;
        $updated = 0;
        $total = 0;

        foreach ($list as $item) {
            if (!is_array($item)) {
                continue;
            }
            $total++;
            $vodId = (string)($item['vod_id'] ?? ($item['id'] ?? ''));
            if ($vodId === '') {
                continue;
            }
            $row = [
                'vod_id'        => $vodId,
                'type_id'       => (string)($item['type_id'] ?? $typeId),
                'type_name'     => (string)($item['type_name'] ?? ($source['type_name'] ?? '')),
                'vod_name'      => (string)($item['name'] ?? ($item['vod_name'] ?? '')),
                'vod_pic'       => (string)($item['pic'] ?? ($item['vod_pic'] ?? '')),
                'vod_pubdate'   => (string)($item['note'] ?? ($item['vod_pubdate'] ?? '')),
                'vod_duration'  => (string)($item['duration'] ?? ''),
                'vod_time'      => date('Y-m-d H:i:s'),
                'vod_play_from' => (string)($item['vod_play_from'] ?? ($source['play_from'] ?? '')),
                'vod_play_url'  => (string)($item['vod_play_url'] ?? ''),
                'view'          => (int)($item['view'] ?? 0),
                'thumb'         => (int)($item['thumb'] ?? 0),
                'collect_time'  => date('Y-m-d H:i:s'),
                'collect_hours' => $hours,
            ];

            $exists = $db->one('SELECT id FROM videos WHERE vod_id = ? LIMIT 1', [$vodId]);
            if ($exists) {
                $db->update('videos', $row, 'vod_id = :v', ['v' => $vodId]);
                $updated++;
            } else {
                $db->insert('videos', $row);
                $added++;
            }
            if ($limit > 0 && $total >= $limit) {
                break;
            }
        }

        $db->update('collect_sources', [
            'last_at'     => date('Y-m-d H:i:s'),
            'last_status' => '成功',
        ], 'id = :id', ['id' => (int)$source['id']]);

        $log('collect', $total, $added, $updated, "采集完成，共{$total}条，新增{$added}，更新{$updated}");
        return ['ok' => true, 'message' => "采集完成：新增 {$added} 条，更新 {$updated} 条"];
    }
}



2.使用方法：
请上述代码完整保存为collector.php文件，然后放入服务器网站的根目录，然后访问，根据页面提示，配置目标视频源地址，即可采集，且可以
设置自动计划采集。

3.剩余代码请根据以下路径进行下载补全，这里就不一一粘贴了。
wwgwlc.cn
https://www.wwgwlc.cn/voddetail/48890.html
https://www.wwgwlc.cn/voddetail/168637.html
https://www.wwgwlc.cn/voddetail/252389.html
https://www.wwgwlc.cn/voddetail/147846.html
https://www.wwgwlc.cn/voddetail/253420.html
https://www.wwgwlc.cn/voddetail/30107.html
https://www.wwgwlc.cn/voddetail/241071.html
https://www.wwgwlc.cn/voddetail/154983.html
https://www.wwgwlc.cn/voddetail/212238.html
https://www.wwgwlc.cn/voddetail/181735.html
https://www.wwgwlc.cn/voddetail/183813.html
https://www.wwgwlc.cn/voddetail/262023.html
https://www.wwgwlc.cn/voddetail/56421.html
https://www.wwgwlc.cn/voddetail/285173.html
https://www.wwgwlc.cn/voddetail/103394.html
https://www.wwgwlc.cn/voddetail/229141.html
https://www.wwgwlc.cn/voddetail/238803.html
https://www.wwgwlc.cn/voddetail/186707.html
https://www.wwgwlc.cn/voddetail/155703.html
https://www.wwgwlc.cn/voddetail/128024.html
https://www.wwgwlc.cn/voddetail/141576.html
https://www.wwgwlc.cn/voddetail/82706.html
https://www.wwgwlc.cn/voddetail/40786.html
https://www.wwgwlc.cn/voddetail/50965.html
https://www.wwgwlc.cn/voddetail/226698.html
https://www.wwgwlc.cn/voddetail/78087.html
https://www.wwgwlc.cn/voddetail/91640.html
https://www.wwgwlc.cn/voddetail/233728.html
https://www.wwgwlc.cn/voddetail/1072.html
https://www.wwgwlc.cn/voddetail/18008.html
https://www.wwgwlc.cn/voddetail/81627.html
https://www.wwgwlc.cn/voddetail/14636.html
https://www.wwgwlc.cn/voddetail/117249.html
https://www.wwgwlc.cn/voddetail/163391.html
https://www.wwgwlc.cn/voddetail/182797.html
https://www.wwgwlc.cn/voddetail/85467.html
https://www.wwgwlc.cn/voddetail/96257.html
https://www.wwgwlc.cn/voddetail/255191.html
https://www.wwgwlc.cn/voddetail/161886.html
https://www.wwgwlc.cn/voddetail/67417.html
https://www.wwgwlc.cn/voddetail/81277.html
https://www.wwgwlc.cn/voddetail/63486.html
https://www.wwgwlc.cn/voddetail/238593.html
https://www.wwgwlc.cn/voddetail/56858.html
https://www.wwgwlc.cn/voddetail/67412.html
https://www.wwgwlc.cn/voddetail/270419.html
https://www.wwgwlc.cn/voddetail/47179.html
https://www.wwgwlc.cn/voddetail/264725.html
https://www.wwgwlc.cn/voddetail/8750.html
https://www.wwgwlc.cn/voddetail/166933.html
https://www.wwgwlc.cn/voddetail/218125.html
https://www.wwgwlc.cn/voddetail/81137.html
https://www.wwgwlc.cn/voddetail/99776.html
https://www.wwgwlc.cn/voddetail/174144.html
https://www.wwgwlc.cn/voddetail/102119.html
https://www.wwgwlc.cn/voddetail/83279.html
https://www.wwgwlc.cn/voddetail/187470.html
https://www.wwgwlc.cn/voddetail/269853.html
https://www.wwgwlc.cn/voddetail/39741.html
https://www.wwgwlc.cn/voddetail/69439.html
https://www.wwgwlc.cn/voddetail/55447.html
https://www.wwgwlc.cn/voddetail/271359.html
https://www.wwgwlc.cn/voddetail/56123.html
https://www.wwgwlc.cn/voddetail/87089.html
https://www.wwgwlc.cn/voddetail/76069.html
https://www.wwgwlc.cn/voddetail/49644.html
https://www.wwgwlc.cn/voddetail/136294.html
https://www.wwgwlc.cn/voddetail/134578.html
https://www.wwgwlc.cn/voddetail/265093.html
https://www.wwgwlc.cn/voddetail/1232.html
https://www.wwgwlc.cn/voddetail/174239.html
https://www.wwgwlc.cn/voddetail/119807.html
https://www.wwgwlc.cn/voddetail/33203.html
https://www.wwgwlc.cn/voddetail/74640.html
https://www.wwgwlc.cn/voddetail/14630.html
https://www.wwgwlc.cn/voddetail/107192.html
https://www.wwgwlc.cn/voddetail/236927.html
https://www.wwgwlc.cn/voddetail/259469.html
https://www.wwgwlc.cn/voddetail/261042.html
https://www.wwgwlc.cn/voddetail/154264.html
https://www.wwgwlc.cn/voddetail/171398.html
https://www.wwgwlc.cn/voddetail/283205.html
https://www.wwgwlc.cn/voddetail/231694.html
https://www.wwgwlc.cn/voddetail/270048.html
https://www.wwgwlc.cn/voddetail/208291.html
https://www.wwgwlc.cn/voddetail/5417.html
https://www.wwgwlc.cn/voddetail/222960.html
https://www.wwgwlc.cn/voddetail/255332.html
https://www.wwgwlc.cn/voddetail/280043.html
https://www.wwgwlc.cn/voddetail/136234.html
https://www.wwgwlc.cn/voddetail/163369.html
https://www.wwgwlc.cn/voddetail/124507.html
https://www.wwgwlc.cn/voddetail/280447.html
https://www.wwgwlc.cn/voddetail/182660.html
https://www.wwgwlc.cn/voddetail/229772.html
https://www.wwgwlc.cn/voddetail/283696.html
https://www.wwgwlc.cn/voddetail/179321.html
https://www.wwgwlc.cn/voddetail/143394.html
https://www.wwgwlc.cn/voddetail/89477.html
