ActivityNet-Entities는 ActivityNet Captions 비디오 데이터셋을 기반으로 한 데이터셋이다.

- 총 432개의 object category
- pre-processed object annotation 사용
- original dataset

    10k(training) / 2.5k(validation) /2.5k(testing)

- event segments & sentence description

    35k / 8.6k / 8.5k 

- bounding box

    105k / 26.5k / 26.1k

- annotation(train / val)

### 상세 dataset

- data/tools/stanford-corenlp-full-2018-02-27 **(4.0K)**
    - grounding evaluation을 위한 dataset이다.
- data/data/anet/cap_anet_trainval.json **(16M)** && /data/data/anet/dic_anet.json **(5.9M)**

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d2d6f834-e5c5-45b8-be68-c270e86db98e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d2d6f834-e5c5-45b8-be68-c270e86db98e/Untitled.png)

    - vocab: the 431 object classes (not including the background class)
        - annotations
            - [video name]: identifier of video
                - duration: duration of video
                - segments
                    - [segment id]: segment from video with bounding box annotations
                    - timestamps: start and end timestamps of segment
                    - process_clss: object class of all the bounding boxes
                    - tokens: tokenized sentence
                    - frame_ind: frame index of all the bounding boxes
                    - process_idx: the index of the object class in the sentence
                    - process_bnd_box: coordinate of all the bounding boxes (xtl, ytl, xbr, ybr)
                    - crowds: whether the box represents a group of objects

    ```python
    "v_nlkmPF8TBdQ": {"duration": 174.57, "segments": {"1": {"process_clss": [["he"], ["pot"]], "tokens": ["The", "cooker", "cuts", "and", "fries", "squid", "in", "a", "pot", ",", "then", "he", "adds", "salt", "and", "vinegar"], "frame_ind": [9, 8], "process_idx": [[11], [8]], "timestamps": [46.26, 71.57], "process_bnd_box": [[30, 0, 669, 403], [12, 55, 655, 398]], "crowds": [0, 0]}, "0": {"process_clss": [["pasta"], ["ingredient"], ["ingredient"]], "tokens": ["People", "gather", "in", "a", "restaurant", ",", "then", "a", "cooker", "shows", "pasta", "and", "ingredients", "while", "talking"], "frame_ind": [6, 9, 8], "process_idx": [[10], [12], [12]], "timestamps": [0.0, 46.26], "process_bnd_box": [[3, 2, 718, 402], [144, 0, 516, 402], [0, 20, 616, 404]], "crowds": [0, 1, 1]}, "3": {"process_clss": [["paper"], ["pot"]], "tokens": ["After", ",", "the", "cooker", "adds", "water", "and", "covers", "the", "pot", "with", "aluminum", "paper"], "frame_ind": [3, 3], "process_idx": [[12], [9]], "timestamps": [106.49, 110.85], "process_bnd_box": [[1, 3, 659, 396], [6, 272, 625, 403]], "crowds": [0, 0]}, "2": {"process_clss": [["tomato"]], "tokens": ["Then", ",", "the", "cooker", "cut", "tomatoes", "and", "add", "to", "the", "squid", ",", "also", "adds", "garlic", ",", "pepper", "and", "green", "vegetables"], "frame_ind": [3], "process_idx": [[5]], "timestamps": [72.45, 106.49], "process_bnd_box": [[1, 135, 568, 392]], "crowds": [0]}, "4": {"process_clss": [["dish"], ["he"], ["pasta"]], "tokens": ["Next", ",", "the", "cooker", "add", "the", "pasta", "to", "the", "squid", "and", "mix", ",", "then", "he", "and", "serves", "in", "a", "dish", "while", "talking"], "frame_ind": [9, 3, 6], "process_idx": [[19], [14], [6]], "timestamps": [110.85, 171.08], "process_bnd_box": [[0, 91, 719, 403], [325, 0, 719, 404], [0, 150, 719, 404]], "crowds": [0, 0, 0]}}}}
    ```

    ```python
    # dic_anet.json
    {"vid_id": "v_pgmfi9ADZuU", "seg_id": "2", "split": "hidden_test", "id": "v_pgmfi9ADZuU_segment_02"}
    ```

    - preprocessed annotation file이다.
    - ActivityNet-Entities의 repo의 데이터를 이용해서 prepro_dic_anet.py로 reproduce 가능
- fc6_feat_100rois **(2.8M)**
    - npy 파일로 구성
    - region feature
- rgb_motion_1d **(1.3M)**
    - npy 파일로 구성
    - ground-truth caption annotations
- anet_entities_prep*
    - 이거는 captioning할 때 필요
- anet_detection_vg_fc6_feat_100rois.h5
    - region coordinate이 포함되어 있는 파일
- anet_res101_vg_feat_10x100prop.yml
    - 코드 실행시키기 위한 dataset 경로 저장 파일

 

> 여러 npy파일을 h5로 합치면 데이터 로딩 속도가 향상된다.